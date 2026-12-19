# Framework（已归档 / 停止维护）

> **⚠️ 状态声明：本项目已正式归档，不再继续维护。**
>
> 本仓库原为 2020–2024 年间积累的个人 Unity 客户端框架实验田（Unity `2021.3.29f1`）。由于仓库内存在多套历史方案并存（AssetBundle / Addressables、XLua / C# DLL、多套对象池与单例）、无 `.asmdef` 程序集分层、部分模块为移植半成品，整体继续维护和排雷的成本远高于按现代 Unity 生态重新搭建。
>
> **本仓库现作为只读技术归档保留，仅用于查阅与抽离其中有价值的设计思路和独立工具。**

---

## 一、值得留档和复用的有价值资产

| 优先级 | 资产 | 仓库路径 | 核心价值 |
| --- | --- | --- | --- |
| ⭐⭐⭐ | **Protobuf C# 零 GC 与对象池复用改造** | `Tool/protobuf优化/` | 修改 `protoc 21.12` 代码生成器与运行时源码，解决反序列化 GC 与消息对象复用问题 |
| ⭐⭐⭐ | **ARPG 技能配置数据模型（Proto）** | `proto/*.proto` | 完整的商业动作游戏技能 / Buff / 子弹 / 陷阱 / 特效 / 震屏 / 曲线配置结构蓝图 |
| ⭐⭐ | **基于优先队列的帧定时器** | `Assets/Scripts/Game/Base/Utils/Timer/`、`Queue/` | `FrameTimer` + `KeyedPriorityQueue`，支持延迟、循环与按 ID 删除 |
| ⭐⭐ | **零 GC 字符串 / 复用缓冲区** | `Assets/Scripts/UIControlBinding/Common/NoGcString.cs`、`Assets/Scripts/Game/Base/String/SharedStringBuilder.cs` | 高频 UI 文本原地写入与 `[ThreadStatic]` 复用 `StringBuilder` |
| ⭐ | **UI 控件绑定工具** | `Assets/Scripts/UIControlBinding/` | Prefab 控件拖拽绑定与代码生成（基于 `easy66/UIControlBinding`） |
| ⭐ | **移动端贴图批量压缩脚本** | `Assets/Editor/TextureCompressOnPhone/TextureCompressOnPhone.cs` | 反射读取源图宽高 + Alpha 检测，一键设置 Android / iOS 贴图压缩格式 |
| ⭐ | **UGUI 富文本扩展（学习参考）** | `Assets/Scripts/EngineExtend/UI/Common/Extension/RichText/` | 图文混排、超链接及 UGUI 网格顶点修改实现参考 |
| ⭐ | **字体瘦身工具包** | `Tool/字体库优化/` | `FontZip64.exe` + 常用汉字表，用于移动端 TTF 裁剪减包 |

---

## 二、核心思路总结

### 1. Protobuf C# 零 GC 与对象池复用（`Tool/protobuf优化/`）

**要解决的痛点**：
原生 `Google.Protobuf` 在高频网络通信或配置加载场景下存在两个经典问题：
1. `MergeFrom` 反序列化到已有对象时，对 `RepeatedField` 和 `MapField` 只做 `Add` 不做 `Clear`，导致协议对象无法直接放进对象池重复使用；
2. 每次调用 `MessageExtensions.MergeFrom(byte[])` 都会 `new CodedInputStream(data)`，持续产生托管堆分配和 GC 压力。

**改造思路（编译器层 + 运行时层双管齐下）**：
- **编译器层（`Tool/protobuf优化/csharp_fixed/`，基于 `protobuf 21.12` 修改 21 个生成器文件）**：
  - 在 `csharp_message.cc` 中新增 `GenerateResetMethods`，为每个生成的 `IMessage` 自动生成 `public void Reset()`，遍历所有字段调用各字段生成器的 `GeneratorClearCode`（容器类 `Clear()`、基础类型归零、子消息复位）；
  - 在 `GenerateMergingMethods`（`MergeFrom(T other)`）和 `GenerateMainParseLoop`（反序列化主循环入口）自动插入 `Reset();`，让旧对象在复用反序列化前自动清空脏数据。
- **运行时层（`Tool/protobuf优化/源码修改解决GC/`）**：
  - 修改 `CodedInputStream`（`CodedInputStream_fixed.cs`），去掉字段 `readonly` 限制，新增 `Reset(byte[] buffer, int bufferPos, int bufferSize)`；
  - 修改 `MessageExtensions`（`MessageExtensions_fixed.cs`），复用静态 `CodedInputStream` 实例替代每次 `new`。
- **复用注意事项**：当前 `MessageExtensions.input` 为普通静态字段，仅适合 Unity 主线程单线程解包；若在新项目中用于多线程网络收包，需改为 `[ThreadStatic]` 或对象池租借。

---

### 2. ARPG 动作游戏技能配置模型与轻量 ECS 思路

**数据模型分层（`proto/*.proto`）**：
这套配置协议结构清晰、字段完备，非常适合在新项目中直接作为表结构设计的参考字典：
- **角色入口（`unit_config.proto`）**：`unit_data` 关联职业、模型/动画路径、默认外显（`avatar_sub`）与技能 ID 列表。
- **技能主体（`skillnew_config.proto`）**：
  - `skillnew_data` → 多个 `SkillActionInfo`（动作片段、时长、起播点、融合时间、打断/结束条件、`MotionInfo` 位移轨迹）→ 多个 `FrameEvent`（按帧触发：子弹、直接伤害、陷阱、Buff、特效、音效、相机震动/缩放/模糊、转向、霸体、推怪等）；
  - **目标筛选抽象（`eventpick_data`）**：统一描述圆形 / 矩形 / 扇形 AOE，支持中心点类型（自身 / 锁定目标 / 施法点）、方向偏移、目标阵营、挑选策略（最近 / 最低血量 / 随机 / 锁定）、以及 Y 轴高度检测；
  - **效果输出抽象（`OutputItem`）**：将伤害公式、属性修改、Buff、特效、陷阱、被击动作、震屏、子弹等全部收口到统一的 `EOutputType` + `EOutputTime`（开始 / 结束 / 周期 / 触发时）输出列表。
- **外围战斗表**：`buff_config.proto`、`bullet_config.proto`、`trap_config.proto`、`effect_config.proto`、`shake_config.proto`、`skillmove_config.proto`、`anim_curve_config.proto` 各自独立成表，通过 ID 被技能帧事件与输出项引用。

**运行时轻量 ECS 拆分（`Assets/Scripts/Game/Core/EngineExtend/Skill/`）**：
- `Component*`（如 `ComponentSkill`、`ComponentBuff`、`ComponentAnimation`、`ComponentEffectManager`）仅存实体状态数据，由 `ComponentManager` 按内部模块 ID 集中管理；
- `System*`（如 `SystemSkill`、`SystemBuff`、`SystemMove`、`SystemAnimation`）只负责按帧遍历对应组件驱动逻辑，由 `SystemManager` 统一 `Update`；
- `Utility*` 封装跨组件通用操作，`SkillModuleMain` + `SkillPlayOutput` 对外暴露最小接口，实现技能表现层与具体游戏业务解耦。

**编辑器“零额外标注”属性面板思路（`Assets/Editor/SkillEditorNormal/` + `ProtoDescription.cs`）**：
- 利用反射遍历配置类的属性自动绘制 IMGUI 面板（`AttrGUIHelper` / `GUIHelper`）；
- 启动时扫描 `proto/*.proto` 解析字段与枚举末尾的 `//` 注释（`ProtoDescription`），自动在编辑器里渲染中文名称和枚举中文下拉，免去在 C# 代码里重复手写 `[Header]` / `[LabelText]` 的维护成本。

---

### 3. 客户端零 GC 与基础工具思路

- **`NoGcString`（`Assets/Scripts/UIControlBinding/Common/NoGcString.cs`）**：预先 `new string('\0', capacity)` 分配固定长度字符串，在 `unsafe` 上下文中通过 `fixed (char* p = s)` 原地写入字符并补 `\0`，再通过 `text.cachedTextGenerator.Invalidate()` + `text.SetVerticesDirty()` 通知 UGUI 重建网格。适合伤害飘字、高频计时器等场景；**注意不可将该字符串作为 Dictionary Key 或跨处缓存引用**（违反 .NET 字符串不可变假设）。
- **`FrameTimer` + `KeyedPriorityQueue`**：用支持按 Key 定位与移除的优先队列管理定时任务，避免每帧全量遍历定时列表，删除定时器可达 `O(log N)`。
- **`UIControlBinding`**：编辑期将 Prefab 上常用控件序列化在 `UIControlData` 中并一键生成强类型绑定代码，规避运行时路径查找和字符串硬编码。

---

## 三、不继续维护的具体原因与避坑记录

1. **架构碎片化**：资源管理并存 `Scripts/Core/AssetBundle`（老式自研 + XLua）与 `Resource/Addressables/ResourceManager` 两套；对象池、单例、配置管理器均有重复实现；`Hooks.cs` 中大部分核心管理器处于注释状态，`ConfigManager` 存在未实现的 `IConfig` 方法。
2. **遗留实现质量低**：
   - `CodeGenerator.cs` 生成的模板代码存在多处拼写与语法错误，无法直接编译；
   - `SystemSkill.cs`、`SystemTrap.cs`、`SystemBuff.cs` 存在逻辑缺陷或大段注释未完成代码；
   - 技能表现强依赖 Unity 早年的 Legacy `Animation` 组件与手写反射 IMGUI，扩展和调试成本高。
3. **版本与生态过时**：Unity `2021.3.29f1` 已停止官方支持，缺少 `.asmdef` 分层，热更方案停留在 `XLua`。

---

## 四、新项目现代替代选型建议

如果基于本仓库的经验开启新 Unity 项目，建议直接采用以下现代方案替代本框架的对应模块：

- **Unity 版本**：Unity `2022.3 LTS` 或 `Unity 6` + 规范的 `.asmdef` 程序集拆分
- **资源管理**：[YooAsset](https://github.com/tuyoogame/YooAsset) 或新版 Addressables
- **配置表工具链**：[Luban](https://github.com/focus-creative-games/luban)（替代手写 `CodeGenerator` 与自维护 proto 配表）
- **热更新**：[HybridCLR](https://github.com/focus-creative-games/hybridclr)（纯 C# 热更，替代 `XLua`）
- **富文本与字体**：Unity 官方 **TextMeshPro**（原生 `<sprite>` / `<link>` / SDF 字体，替代自研 `RichText`）
- **技能 / 动作系统**：沿用本仓库 `proto/*.proto` 的数据模型思路，运行时改用 **Playables API / Timeline**，编辑器层改用 **Odin Inspector** 或 **UI Toolkit** 重新实现
