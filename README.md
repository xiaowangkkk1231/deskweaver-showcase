# DeskWeaver

**面向 Windows 的 AI 智能体协作与多节点自动化平台**

[体验智能体审批](https://xiaowangkkk1231.github.io/deskweaver-showcase/) · [从任务授权开始](https://xiaowangkkk1231.github.io/deskweaver-showcase/#draft) · [外部 MCP 协作](https://xiaowangkkk1231.github.io/deskweaver-showcase/#mcp) · [智能监管中心](https://xiaowangkkk1231.github.io/deskweaver-showcase/#supervision) · [智能体专题](guides/agents.md) · [三分钟讲解稿](guides/walkthrough.md)

> “请核对 24 份资料的去向。只更新交接单，保留全部原件。”

智能体读取两份清单，运行核对程序，发现第 24 份资料与已有文件同名。它把准备修改的两行文字摆在你面前，等你决定是否写入。你可以拒绝，也可以接手核对原件，补一句说明，再交还给它生成摘要。

DeskWeaver 让这样的协作发生在实际工作的 Windows 电脑上。人可以给 AI 指定任务、工具和工作范围，观察执行、审批动作、接管桌面或工作区，最后验收结果。团队也可以把已经稳定的流程交给调度中心，在多台电脑上按计划运行。智能监管中心持续检查设备、应用和任务状态，出现异常时把诊断依据和处置建议交给值班员。

[![智能体工作台中的任务目标、工具记录、修改差异和人工审批选项](assets/agent.png)](https://xiaowangkkk1231.github.io/deskweaver-showcase/#agent)

> **展示版**　文档介绍完整平台。演示中的对话、设备、文件、任务和时间均为模拟数据。页面只切换预设场景，不调用模型、运行脚本或连接真实电脑。

## 先试一次人机协作

| 入口 | 你可以尝试的操作 | 观察重点 |
| --- | --- | --- |
| [内置智能体](https://xiaowangkkk1231.github.io/deskweaver-showcase/#draft) | 检查目标和授权，再启动任务 | 智能体依据运行结果提出具体的文件修改 |
| [审批与拒绝](https://xiaowangkkk1231.github.io/deskweaver-showcase/#agent) | 先拒绝，再回到审批前选择批准 | 同一个请求的两种结果，原件始终保留 |
| [人工接管](https://xiaowangkkk1231.github.io/deskweaver-showcase/#human) | 核对差异，保存说明并交还智能体 | 交还后会话保持暂停，选择继续才恢复执行 |
| [验收与返工](https://xiaowangkkk1231.github.io/deskweaver-showcase/#review) | 退回补充依据，查看修订版再验收 | 自动检查能确认文件生成，业务判断由人完成 |
| [外部 MCP 智能体](https://xiaowangkkk1231.github.io/deskweaver-showcase/#mcp) | 在隔离副本验证样本，查看候选版本的预检结论 | 测试证据不足时保留现有计划 |

**内置智能体**由平台管理会话。模型结合目标与工具结果提出下一步，控制台检查权限，Windows 节点执行允许的操作。人可以查看时间线、程序输出、桌面画面和工作区差异。遇到异常时，可以暂停、接管或紧急停止。

**外部智能体**可以通过 MCP（模型上下文协议）参与工作。支持 MCP 的客户端可以加入获准的会话，也可以在单独授权下调试脚本副本、检查发布方案、管理计划或协助处理设备故障。

[阅读智能体专题](guides/agents.md) 了解工具调用、人工审批、控制权交接、任务验收和中断恢复。

## 智能监管中心

三台电脑都在线，桌面 B 上负责预览文件的应用却已退出。后台巡检发现异常并更新同一条事件，监管智能体读取证据，建议只启动预览工具。管理员可以拒绝，也可以批准后等待桌面空闲。收到启动回执后，平台还会连续检查应用是否保持运行。

[![智能监管中心显示桌面 B 的应用异常、巡检时间线和监管智能体接入状态](assets/supervision.png)](https://xiaowangkkk1231.github.io/deskweaver-showcase/#supervision)

| 试一试 | 观察结果 |
| --- | --- |
| [智能体未接入](https://xiaowangkkk1231.github.io/deskweaver-showcase/#unattended) | 规则仍能记录异常，事件等待智能体领取。 |
| [审批维护建议](https://xiaowangkkk1231.github.io/deskweaver-showcase/#diagnosis) | 管理员核对目标和影响范围，正在使用的桌面不会被抢占。 |
| [模拟回执丢失](https://xiaowangkkk1231.github.io/deskweaver-showcase/#uncertain) | 保留原动作并等待核实，避免再次启动应用。 |
| [验证恢复](https://xiaowangkkk1231.github.io/deskweaver-showcase/#verification) | 第三次检查正常时确认应用恢复，再次异常时重新计数。 |

[打开智能监管中心](https://xiaowangkkk1231.github.io/deskweaver-showcase/#supervision) · [了解巡检、授权与恢复验证](guides/supervision.md)

## 智能体和调度中心怎样配合？

在这个例子里，九点触发的定时任务负责归档，归档结束后，值班员请智能体核对差异。另一名外部智能体在验证环境里评估下一版脚本。日常生产、异常判断和版本改进分别留下记录。

[![运行概览中的三台设备、人工占用和归档排队时间](assets/home.png)](https://xiaowangkkk1231.github.io/deskweaver-showcase/#home)

## 平台解决的三个问题

### 同一块桌面，谁能操作？

有些流程只能在已登录的 Windows 应用中完成。脚本运行到“保存”时，如果有人刚好切换了窗口，下一次输入就可能落到另一份文件里。DeskWeaver 将桌面控制权纳入调度。通过平台发起的人工控制、自动任务和维护操作需要协调占用时间。观察者可以看进度，需要输入时再按权限取得控制权。

### 同一份脚本，今天跑的是哪一版？

自动化任务往往依赖特定的 Python 环境、浏览器状态和业务配置。DeskWeaver 将脚本发布、节点安装、配置版本和计划绑定分别记录。开发者可以先在小范围验证新版，日常计划继续使用已验证的组合。排查差异时，可以从某一次运行追溯当时使用的版本。

### 同一次任务，凭什么判断已经完成？

调度服务记录计划何时触发，执行节点报告进程何时开始和结束，业务方核对输出是否符合预期。三方回答的问题各不相同。把这些记录按时间串起来，值班员能判断问题发生在等待桌面、执行脚本还是检查结果的阶段。

## 回看归档任务的四个阶段

| 打开场景 | 重点看什么 | 案例中的判断 |
| --- | --- | --- |
| [01　运行概览](assets/home.png) | 桌面的使用者和等待队列 | 桌面 A 在人工抽查，另两台电脑继续工作。 |
| [02　任务调度](assets/schedule.png) | 计划时间、实际启动和回执 | 节点上已经有对应任务，继续跟踪这次运行。 |
| [03　脚本与发布](assets/release.png) | 计划绑定与候选版本 | 当前使用 v2.3 和配置 C7，v2.4 仍在验收。 |
| [04　审计记录](assets/audit.png) | 输入、输出以及保留项 | 24 份输入中有 23 份已归档，余下 1 份由值班员确认。 |

[进入交互演示](https://xiaowangkkk1231.github.io/deskweaver-showcase/) 后，从导航选择“运行概览”即可查看调度回放。离线展示时，下载 [单文件演示页](docs/index.html) 并用现代浏览器打开即可。GitHub 文件页可用 **Download raw file** 保存该文件。演示不依赖安装包、账号、外部字体或网络服务。

## 完整平台有哪些能力？

| 使用者 | 日常工作 | DeskWeaver 提供的支持 |
| --- | --- | --- |
| 业务负责人 | 确认当天任务有没有完成 | 查看运行概览、异常事项与近期计划，结合业务结果确认完成情况。 |
| 值班人员 | 找到延迟或中断的原因 | 检查节点在线情况、桌面占用、排队原因、运行日志和恢复记录。 |
| 自动化开发者 | 更新 Python 脚本并控制影响范围 | 管理发布版本、依赖、配置和浏览器环境，先在选定节点上验证。 |
| 监管智能体 | 诊断异常、提出恢复建议 | 领取事件，核对巡检证据，提交限定范围的维护建议，跟踪验证结果。 |
| 平台管理员 | 管理设备与操作权限 | 接入 Windows 节点，检查环境，授权远程会话，查看关键操作记录。 |
| 获授权的 AI 智能体 | 协助查询、排障和维护 | 通过 MCP 请求允许的工具，在指定节点与工作范围内协作，人可以介入或收回控制。 |

## 一次运行背后的系统

```mermaid
flowchart TB
    Human["值班人员 · 浏览器"] --> Console["Web 控制台"]
    Human --> Session["内置智能体会话"]
    Session <--> Model["模型与工具请求"]
    Session --> Control["审批、接管与验收"]
    Control --> Console
    Agent["外部智能体"] --> Gateway["MCP 授权入口"]
    Gateway --> Console
    Library["脚本版本与配置"] --> Console
    Console <--> Records["计划、运行与审计记录"]
    Console --> Dispatch["检查执行条件与桌面占用"]
    Dispatch --> A["Windows 桌面 A"]
    Dispatch --> B["Windows 桌面 B"]
    A --> Feedback["任务状态与输出"]
    B --> Feedback
    Feedback --> Console
    Feedback --> Monitor["智能监管中心"]
    Monitor --> Diagnosis["规则巡检与智能体诊断"]
    Diagnosis --> Control
```

每一台受管 Windows 电脑称为一个**节点**。控制台负责决定何时派发、派给谁并保存运行记录。节点负责在本机启动任务、管理进程和回报状态。节点管理器为现场人员提供安装、升级和日常维护入口。平台把业务规则留给具体的脚本和负责验收的人。

| 技术 | 在完整平台中的作用 |
| --- | --- |
| Node.js、Express、SQLite | 控制台服务、计划管理、持久化队列和历史记录 |
| 原生 JavaScript、CSS、Bootstrap | 控制台交互、设备状态和任务视图 |
| 模型服务与工具调用 | 根据会话目标和执行反馈选择动作，结合自动检查与人工验收判断结果 |
| MCP、WebSocket | 智能体工具接入、远程会话与实时通信 |
| Windows、C# Windows Forms、PowerShell | 节点安装、桌面管理和维护工具 |
| Python、浏览器自动化 | 执行业务任务，使用相应的依赖和浏览器环境 |

## 继续了解

- [智能监管中心](guides/supervision.md) 通过一次应用退出事件，讲清巡检发现、智能体诊断、审批和恢复验证。
- [智能体协作专题](guides/agents.md) 用两条完整案例说明内置智能体和外部客户端如何与人分工。
- [产品与使用场景](guides/product.md) 介绍适用团队、一天的工作流程、智能体的分工，以及何时适合使用桌面自动化。
- [技术架构与工程取舍](guides/architecture.md) 解释调度与执行的职责、排队和恢复策略、版本管理与系统限制。
- [三分钟演示讲稿](guides/walkthrough.md) 提供可直接讲述的解说、界面图和常见问题，适合项目汇报或技术交流。

本仓库只提供文字、演示截图与单文件 HTML/CSS。智能体编排、模型接入、调度引擎、节点执行器、远程控制、权限校验、业务脚本、生产配置和部署资料均未随展示版发布。示例中的耗时和数量用于解释流程，不代表实际部署规模或性能。
