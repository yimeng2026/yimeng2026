<div align="center">

# yimeng2026

**用可审查的证据研究万物理论，并把同一套方法做成能跑的科研基础设施。**

理论线 `TOE-SYLVA → PFE` ｜ 工程线 `BloomBloomGarden + 4 个 L2 卫星仓`

**7 业务仓 + 2 治理仓（门户、evidence-schema）= 9 · 1 个在线 API · 0 个已完成的万物理论**

[30 秒导航](#nav) · [双主线地图](#map) · [九仓索引](#repos) · [在线入口](#online) · [当前阶段](#stage)

</div>

---

<a id="nav"></a>
## 30 秒导航

| 你想知道 | 一句话答案 | 去处 |
|---|---|---|
| 这个账户在做什么 | 研究万物理论（TOE-SYLVA）及其工程化（PFE），并自建一套无界面、可审计的科研基础设施（BloomBloomGarden） | [双主线地图](#map) |
| 从哪里进入 | 先看在线 API 是否活着；再从「理论总纲」或「工程枢纽」二选一读 README | [在线入口](#online) |
| 哪个仓库是活的 | 工程枢纽 `bloombloomgarden`（2026-11-26 生产部署）；理论总纲 `TOE-SYLVA`（2026-11-10 提交，维护中） | [九仓索引](#repos) |

---

<a id="map"></a>
## 双主线地图

```text
┌─ 理论线：研究「为什么成立」 ─────────────────────────────────────┐
│                                                                 │
│  L0  TOE-SYLVA   学术总纲 · Lean 4 形式化 · 机器证明与证据治理     │
│        │  定理 / 反例 / 开放问题（只读引用，不回写）                │
│        ▼                                                        │
│  L1  PFE        工程应用 · 精密拟合 · 数值验证与自主研究代理        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                              ▲
                              │ 外部复核 / 证据包 / 展示层
┌─ 工程线：研究「怎么跑起来、怎么被审查」 ───────────────────────────┐
│                                                                 │
│  L1  BloomBloomGarden 【HUB】  无界面研究 API + Kimi 执行集群      │
│        ├── L2  garden-ecosystem          可靠性 / 世界状态 / 评测 / 证据适配器 │
│        ├── L2  garden-widgets            11 个静态研究组件 + 证据快照画廊     │
│        ├── L2  observer-method-gardener  49 张方法卡 + 107 帖 / 2103 图审查   │
│        └── L2  frontier-breakthrough     全球 AI for Science 目录 + 可复现验证 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

- **层级**：`L0` 理论源头（工程仓不可改写）→ `L1` 对外枢纽 / 工程主线 → `L2` 可独立运行的卫星仓。
- **枢纽地位**：`BloomBloomGarden` 是唯一同时连接四个 L2 卫星仓的运行时；卫星仓互不依赖，也不反向控制枢纽。
- **跨线**：`frontier-breakthrough` 的证据包与 `garden-widgets` 的快照同时服务两条主线；`observer-method-gardener` 的方法卡直接喂给花园的 `structure_proposer / evidence_skeptic / theory_gardener` 工作流。

---

<a id="repos"></a>
## 九仓索引

> 每仓一行。语言取 GitHub 主语言判定；状态按最近提交判定（14 天内 = 活跃，否则 = 维护中）。

| 层级 | 仓库 | 一句话定位 | 语言 | 状态 | 最近更新 |
|---|---|---|---|---|---|
| L0 | [TOE-SYLVA](https://github.com/yimeng2026/TOE-SYLVA) | 可审查的数学物理与形式化研究工程；不是已完成的万物理论 | ![Lean](https://img.shields.io/github/languages/top/yimeng2026/TOE-SYLVA) | ![maintained](https://img.shields.io/badge/status-maintained-yellow) | 2026-11-10 |
| L1 | [PFE](https://github.com/yimeng2026/PFE) | TOE-SYLVA 的工程应用：精密拟合、数值验证与自主研究代理 | ![Lean](https://img.shields.io/github/languages/top/yimeng2026/PFE) | ![active](https://img.shields.io/badge/status-active-brightgreen) | 2026-11-26 |
| L1 | [bloombloomgarden](https://github.com/yimeng2026/bloombloomgarden) | **工程枢纽**：Kimi 驱动的无界面研究 API + Express 编排后端 | ![TypeScript](https://img.shields.io/github/languages/top/yimeng2026/bloombloomgarden) | ![active](https://img.shields.io/badge/status-active-brightgreen) | 2026-11-26 |
| L2 | [garden-ecosystem](https://github.com/yimeng2026/garden-ecosystem) | 花园生态适配层：可靠性、世界状态、评测与证据接口（Python 标准库） | ![Python](https://img.shields.io/github/languages/top/yimeng2026/garden-ecosystem) | ![maintained](https://img.shields.io/badge/status-maintained-yellow) | 2026-11-12 |
| L2 | [garden-widgets](https://github.com/yimeng2026/garden-widgets) | 11 个可审计研究组件与静态证据快照画廊 | ![HTML](https://img.shields.io/github/languages/top/yimeng2026/garden-widgets) | ![maintained](https://img.shields.io/badge/status-maintained-yellow) | 2026-11-06 |
| L2 | [observer-method-gardener](https://github.com/yimeng2026/observer-method-gardener) | 千界花园开放方法卡包：49 张方法卡 + 公开账号审查 | ![Python](https://img.shields.io/github/languages/top/yimeng2026/observer-method-gardener) | ![active](https://img.shields.io/badge/status-active-brightgreen) | 2026-11-26 |
| L2 | [frontier-breakthrough](https://github.com/yimeng2026/frontier-breakthrough) | 前沿共生计划：全球 AI for Science 目录、证据分级与可复现验证 | ![Python](https://img.shields.io/github/languages/top/yimeng2026/frontier-breakthrough) | ![active](https://img.shields.io/badge/status-active-brightgreen) | 2026-11-26 |

**规模参考**：TOE-SYLVA 跟踪文件 146,072 / .lean 142,316 / 批量 140,930（SYLVA_Proven* 119,864 + 域编号 21,066）/ 人工策划 .lean 1,386（手写核心约 456）；批量生成模块不计入理论规模。PFE 含 v1–v18 工程堆栈与 80+ 理论框架沙盒；BloomBloomGarden 已登记 457 个操作；frontier-breakthrough 有 361 节点 / 1091 条边的证据图谱。

### 治理层（2 个）

> 治理仓不计入业务主线：门户只承载索引与入口，evidence-schema 只定义证据标准；二者均不参与理论线 / 工程线的运行。

| 层级 | 仓库 | 一句话定位 | 语言 | 状态 | 最近更新 |
|---|---|---|---|---|---|
| G0 | [yimeng2026/yimeng2026](https://github.com/yimeng2026/yimeng2026) | 账户门户：双主线地图、仓库索引、在线入口与当前阶段（本页） | Markdown | 活跃 | 2026-11-26 |
| G1 | [evidence-schema](https://github.com/yimeng2026/evidence-schema) | 全生态证据标准的单一事实源：只放规范与校验器，不放业务代码 | Python | 活跃 | 2026-11-26 |

---

<a id="online"></a>
## 在线入口

| 入口 | 地址 | 状态 | 说明 |
|---|---|---|---|
| 花园 Vercel 站点 | **https://bloombloomgarden.vercel.app** | 🟢 生产可用 | 无界面研究 API。2026-11-27 实测根路径返回 `status: "ok"`、`mode: "headless-kimi"`、`interface: "api-only"`；根路径公开可读，控制/研究接口需 `Authorization: Bearer` 令牌 |
| widgets 静态画廊 | **待补** | 🟠 未部署 | 仓库含 11 个组件与 `index.html`。2026-11-27 复核：GitHub Pages API 返回 404、Deployments 为 0 条、仓库树无 `vercel.json` / `CNAME`、仅 `.github/workflows/ci.yml`；候选地址 `garden-widgets.vercel.app` 与 `yimeng2026.github.io/garden-widgets` 均无法打开，故无线上地址。本地预览：`npm run dev -- --host 127.0.0.1 --port 7100` → `http://localhost:7100/` |

> **地址来源与边界**：Vercel 地址取自 `bloombloomgarden` 仓库的 homepage 字段与 Production 部署记录（README 未列，故在此注明）；widgets 仓库经 Pages API（404）、Deployments API（0 条）、仓库树（无 `vercel.json` / `CNAME`）与候选域名实测复核，均无线上地址，按规则标注「待补」，不编造。
>
> 自查：`curl -s https://bloombloomgarden.vercel.app/ | jq -r .status` 应返回 `ok`。

---

<a id="stage"></a>
## 当前阶段

**状态条**：`理论线 ● 形式化收敛` ｜ `工程线 ● 枢纽运行` ｜ `证据层 ● 本地可审计` ｜ `在线 ● API 生产可用` ｜ `widgets 画廊 ○ 待补`

| 主线 | 当前阶段 | 判据（可核查） | 下一步 |
|---|---|---|---|
| 理论线 | 形式化收敛期 | 小核心可编译；CHSH 核心与跨模块接口的 `#print axioms` 仅 `propext` / `Classical.choice` / `Quot.sound`；CNF 结构性整改未闭环 | 反例优先于新增模块 |
| 工程线 | 无界面化完成 → 组织内核接入 | 页面 / Vite / Electron 已移除；457 个操作已登记；任务感知组织内核仅交付 API 与界面契约，未宣称新前端页面 | 端到端验证与新前端页面 |
| 卫星层 | 各自独立运行 | garden-ecosystem 主花园桥接已合并、真实 Lean 4.35.0 接入；observer-method-gardener 49 张方法卡；frontier-breakthrough 59 个阶段报告 | 保持与枢纽解耦 |
| 证据层 | 可审计快照 | 11 个组件 + SHA-256 快照；107 帖 / 2103 图已登记 | widgets 线上部署 |
| 在线服务 | API 生产可用 | Vercel Production 2026-11-26；根路径 `status: ok` | 稳定性观测 |

---

## 建议阅读顺序

1. 本页 → 2. `TOE-SYLVA` 的 `framework/REPO_CONSENSUS_COHERENCE_2026.md`（全仓共识与自洽性矩阵）→ 3. `PFE` 的 `docs/TOE_REPOSITORY_GOVERNANCE.md`（分工与准入）→ 4. `bloombloomgarden` 的 `docs/KIMI_HEADLESS_RESEARCH_GUIDE.md`（无界面研究手册）→ 5. 任选一个卫星仓 README

## 边界（先读，避免误解）

- 本账户不以文件数、定理数或论文数证明物理真实性；SYLVA 不是已完成的万物理论。
- 编译通过不等于语义正确；LLM 评议不是独立证明；数值演示不是实验确认。
- 工程仓的结果不回写理论仓；PFE 的 `sylva-release/` 只读引用 TOE-SYLVA。
- 所有在线地址均来自仓库元数据或实测；查不到的标注「待补」，不补造。

---

<div align="center">

**yimeng2026** · 理论线 `TOE-SYLVA → PFE` · 工程线 `BloomBloomGarden` + 4 个 L2 卫星仓

</div>
