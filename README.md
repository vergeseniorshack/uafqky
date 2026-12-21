> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# 概率游乐场 · Probability Playground

A **standalone** probability experiment playground for Double Color Ball / Super Lotto. No network, no accounts, no money of any kind involved.

Spread out 6,400+ real draws and put **78 models** (50 mathematical / 25 mystical / 3 control) on the same stage. Based on the budget you set, it automatically composes tickets (single / multiple / banker-dragging), tracks results over the long run, and finally delivers the verdict — honestly.

> **The core output of this system isn't "predicted numbers" — it's a conclusion**: over the long term, every model (Markov chains and tarot included) shows no statistically significant difference from random picks. The system will show you that conclusion firsthand.

---

## Screenshots

| Today's Picks | Model Plaza |
|---|---|
| ![Today](docs/screenshots/01-今日.png) | ![Model Plaza](docs/screenshots/02-模型广场.png) |

| Ticket Evaluation | Backtest Leaderboard |
|---|---|
| ![Ticket](docs/screenshots/03-票型评估.png) | ![Backtest](docs/screenshots/04-回测榜.png) |

---

## Quick Start

```bash
npm install
npm run dev        # 开发模式，默认 http://localhost:5173
npm run build      # 构建到 dist/
npm run preview    # 预览构建产物
```

Requirements: Node.js 20+.

---

## Building the APK

The Android platform is already set up (the `android/` directory has been generated). Just run:

```bash
npm run cap:sync   # 构建 + 同步到 Android 工程
npx cap open android   # 用 Android Studio 打开
```

In Android Studio: `Build → Build Bundle(s) / APK(s) → Build APK(s)`.

Command-line build:

```bash
export JAVA_HOME=/opt/jdk21          # Capacitor 7 要求 JDK 21
export ANDROID_HOME=/opt/android-sdk # Android SDK 34 + build-tools 34
cd android && ./gradlew assembleDebug
# 产物：android/app/build/outputs/apk/debug/app-debug.apk
```

**Requirements**: JDK 21 (the `capacitor-android` module in Capacitor 7 declares source 21), Android SDK platform 34, and build-tools 34. If you're on a mainland China network, configure a mirror repository for Gradle — otherwise downloading the Gradle distribution and dependencies will be painfully slow.

The repository root already includes a prebuilt debug package: `概率游乐场-v1.0-debug.apk` (about 4.3 MB, debug-signed, containing all 6,438 draws, **fully offline**). Just allow "unknown sources" when installing.

---

## Web Version (Three Ways to Use It)

| Usage | Output | Notes |
|---|---|---|
| **Single file** | `网页版-单文件版.html` | Data is inlined; **just double-click to open**, works even over `file://` |
| **Deployable** | `网页版-可部署/` | Self-contained HTML + JS + data; drop it on any static host |
| **Local development** | `npm run dev` | http://localhost:5173 |

```bash
npm run build:single   # 生成 dist-single/index.html（单文件版）
npm run build          # 生成 dist/（可部署版）
```

> Why does the single-file version inline 1.1 MB of data? Because when you open it by double-clicking via `file://`, the browser blocks fetches to local JSON (CORS). Only after inlining does the web version truly become "open and it works."

**Limitations of the web version**: because of the browser's same-origin policy, it can't connect directly to the official draw API, so adding new data means re-importing a data pack. For automatic updates, use the desktop app or the APK.

---

## Desktop (Windows / macOS / Linux)

Built on **Tauri 2**: the Vue frontend code is 100% reused, and the Rust side does exactly one thing — provide a native HTTP channel that bypasses the browser's same-origin policy, so the desktop app can also **fetch the latest draw data directly**.

```bash
npm run desktop:dev     # 开发模式
npm run desktop:build   # 构建当前平台
npm run desktop:win     # 交叉编译 Windows exe（需 mingw-w64）
```

Requirements: Rust 1.77+ and the platform's WebView runtime (WebView2 on Windows, bundled with Win10/11). On Linux, the first build also needs system libraries such as `libwebkit2gtk-4.1-dev libssl-dev librsvg2-dev`.

---

## Bundled Data

`public/data/lottery-data.json` (about 1.1 MB, already bundled):

| Lottery | Draws | Range | Source |
|---|---|---|---|
| Super Lotto | 2929 | 07001 (2007-05-30) → 26111 | Official sports lottery API |
| Double Color Ball | 3509 | 2003001 (2003) → 2026112 | Official welfare lottery API + supplemented from 500.com |

To re-fetch (the script lives outside the repo at `../scripts/fetch_data.py`):

```bash
python3.11 ../scripts/fetch_data.py --out public/data/lottery-data.json
```

> Note: the 2003–2012 segment of Double Color Ball comes from 500.com and **has no jackpot or prize-tier data**. It's used only for frequency statistics and is excluded from backtesting by default.

---

## Architecture

```
UI 层      Vue 3 + TypeScript + Tailwind          src/views/
业务层     模型引擎 / 票面引擎 / 回测引擎          src/core/
数据层     StorageAdapter（IndexedDB/LocalStorage）src/adapters/
抓取层     NetAdapter（三通道，自动探测）          src/adapters/net.ts
           ├─ Tauri        → Rust 原生层（桌面端，可直连）
           ├─ Capacitor    → OkHttp 原生层（Android，可直连）
           └─ Packet       → 离线数据包（纯网页，不能直连）
原生后端   src-tauri/src/lib.rs                   http_get 命令
```

| Directory | Description |
|---|---|
| `src/core/lottery.ts` | Lottery rules, combination counts, prize-tier logic, prize table |
| `src/core/ticket.ts` | Ticket type enums, **exact probability computation**, budget-optimized scoring |
| `src/core/backtest.ts` | Backtesting engine, permutation test |
| `src/core/backtestRunner.ts` | Sharded executor (interruptible, resumable, bit-for-bit reproducible) |
| `src/core/perf.ts` | Single source of truth for time estimates + local machine calibration |
| `src/core/models/` | 78 models, unified `Model` interface |
| `src/adapters/storage/` | SQLite / IndexedDB / 内存三端存储适配 |
| `src/stores/main.ts` | Pinia 状态与业务编排 |

---

## 核心算法

### 1. 统一模型接口

所有模型（不论数学还是玄学）输出**同一结构**的概率分布，票面引擎一视同仁：

```ts
interface Prediction {
  frontProbs: number[]   // 每个号码的概率权重
  backProbs: number[]
  narrative: string      // 一句话解释
  confidence: number
}
```

塔罗牌抽到「命运之轮」就是给对应数字加权，格式上和马尔可夫链没有任何区别。
这样才能在排行榜上公平竞技。

### 2. 票型精确概率

**复式**（双色球 `n 红 + m 蓝`）：

```
P(命中 k 个红球) = C(6,k) · C(27,n−k) / C(33,n)
P(中蓝球)        = m / 16
```

**胆拖**（`a 胆 + b 拖 + m 蓝`）：

```
P(胆中 i、拖中 j) = C(a,i) · C(b,j) · C(33−a−b, 6−i−j) / C(33,6)
最佳单注命中数     = i + min(j, 6−a)
```

### 3. 一个必须知道的数学事实

> **一等奖概率 = 注数 / 总组合数，与票型无关。**
> 70 注的胆拖和 70 注的单式，头奖概率完全相同。

票型真正改变的是**奖金分布形状**，不是期望值（每注 2 元的期望价值固定）。
所以打分函数不看期望，而看这三个维度：

| 维度 | 说明 |
|---|---|
| `pWin` | 至少中奖概率。双色球中 `P_win ≈ m/16`（中蓝球即保底六等奖） |
| `coverage` | 覆盖号码数 |
| `variance` | 奖金方差（胆拖远高于复式） |

三种偏好因此会选出不同票型（已测试验证）：

| 偏好 | 典型结果 | 逻辑 |
|---|---|---|
| 稳健回本 | `6+15 复式` | 堆蓝球，中奖率 93.8% |
| 均衡性价比 | `6+15 复式` | 中奖率与单位成本概率质量并重 |
| 激进博高奖 | `5胆15拖` | 铺开 21 个号，接受高方差 |

---

## 模型清单（78 个）

### 数学 / 统计（50）

**基础统计 A01–A20**：热号追踪、冷号回补、遗漏值回归、均值回归 MA、指数平滑 EWMA、
马尔可夫链（一阶 / 二阶 / 号码对共现）、泊松拟合、二项显著性检验、贝叶斯（狄利克雷 / 拉普拉斯）、
和值中心回归、跨度极值、AC 值、奇偶大小比、三区比、连号模式、重号概率、尾数分布、同尾号共现

**进阶统计与信息论 A21–A35**：Apriori 关联规则、互信息 PMI、卡方检验、游程检验、
蒙特卡洛、Bootstrap、最大熵、AR 自回归、傅里叶频谱、Hurst 指数、PCA、K-Means、PageRank

**优化与机器学习 A36–A50**：遗传算法、粒子群 PSO、模拟退火、随机森林、梯度提升树、
逻辑回归、线性 SVM、MLP、循环网络（ESN）、隐马尔可夫 HMM、自编码器异常检测、
多臂老虎机 UCB、覆盖设计、正交拉丁方、反向指标

> A36–A50 标记为**重量模型**：搜索类与神经网络类计算昂贵（单次 predict 可达 150 ms）。
> 回测**固定跑全部 78 个模型，不提供跳过开关** —— 证伪的前提是「连最会过拟合的模型都赢不了随机」，
> 这个条件不能交给使用者去破坏。

### 玄学 / 趣味（25）

**日期驱动（12，零输入）**：B01 天干地支、B02 五行生克、B03 河图洛书、B04 玄空飞星、
B05 金钱卦、B06 梅花易数、B07 纳甲筮法、B08 六十四卦、B09 奇门遁甲、B18 数字根、B21 黄历宜忌、B22 二十八宿

**个人命理（6，需档案）**：B10 紫微斗数、B11 八字四柱、B12 生肖、B13 星座、B17 生命灵数、B24 姓名笔画

**随机 / 手动（7）**：B14 塔罗大阿卡纳、B15 凯尔特十字、B16 小阿卡纳、B19 卢恩符文、
B20 卡巴拉、B23 梦境数字、B25 民间抽签

> 个人命理类的数据**仅存本机，永不上送**，可一键清空。

### 对照组（3）

C01 真随机均匀（黄金基线）、C02 恒定号码、C03 机选模拟

---

## 测试与验证

```bash
npm run typecheck        # vue-tsc 类型检查
npm run verify           # 离线断言套件：核心算法 + 存储契约（含 fake-indexeddb）
npm run smoke            # 运行时冒烟
npm run smoke:browser    # 真浏览器冒烟（本地 Chrome + CDP）
npm run probe:info:ui    # 页面上每个数字与独立真值逐项比对
npm run probe:persist:ui # 档案改完即存 / 刷新不丢（跑在 http 上，file:// 不给 IDB）
npm run probe:detail:ui  # 逐期明细弹框
npm run probe:perf       # 回测耗时曲线拟合，校验 core/perf.ts 的系数
```

覆盖内容包括：

- 组合数、双色球 / 大乐透全部奖级判定
- 票型成本公式（7+2 = 14 注 = 28 元）
- **一等奖概率恒等于 注数 / 总组合数**（误差 < 1e-9）
- 概率归一性、各模型输出结构一致性
- 三种偏好必须选出不同票型
- 回测引擎在可预测数据上盈利、在真实数据上必然亏损
- 增量补算逐位等于全量重算（引擎版本一变即整体重算）

真实数据回测结果（120 期，预算 20–30 元）：

| 模型 | 收益率 |
|---|---|
| A01 热号追踪 | -83.9% |
| A06 马尔可夫链 | -84.0% |
| A22 KNN 形态 | -77.9% |
| B01 天干地支 | -72.1% |
| C01 真随机基线 | -83.3% |

玄学模型"打败"了两个数学模型——这就是随机性本身，也是本系统要展示的核心事实。

---

## 免责声明

本系统为概率与统计的实验性玩具，仅用于数据分析与娱乐。彩票开奖为独立随机事件，
历史数据不能预测未来。系统内所有模型的长期表现与随机选号无统计显著差异，
本系统会如实展示这一结论。本系统不提供购彩、代购、荐号服务，不涉及任何资金流转。
请理性对待彩票，量力而行。

---

## 开源协议

[MIT](LICENSE) © 2026 wuyunjiegithub

开奖数据来自体彩 / 福彩官方公开接口与 500.com，仅作社会公开数据的统计展示之用。


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
