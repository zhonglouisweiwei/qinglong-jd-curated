# qinglong-jd-curated

> 经 **202 项全量实测筛选** 与 **兼容性修复** 的青龙面板（Qinglong Panel）京东可用任务精选聚合源。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Curated Tasks](https://img.shields.io/badge/实测保留-34%2F202-brightgreen.svg)](#4-全量实测筛选标准与淘汰原因统计)
[![Audit Baseline](https://img.shields.io/badge/最近全量验证-2026--12-informational.svg)](#4-全量实测筛选标准与淘汰原因统计)
[![Qinglong](https://img.shields.io/badge/Qinglong-%3E%3D2.15%20(实测%20v2.25.0)-orange.svg)](#2-一键接入青龙面板)

---

## 1. 项目定位与背景

传统的青龙第三方脚本聚合库往往包含上百个历史遗留任务，长期运行面临诸多痛点：
- **失效任务堆积**：大量历史活动接口已永久下线（HTTP `404` / 业务码 `2` / 跳转首页 `302`），或第三方 ISV 店铺营销域（`*.isvjcloud.com` 等）已关停/超时，持续调度空耗容器资源。
- **风控与签名阻断**：大量接口已升级原生 App 签名与 WAF 强校验，长期返回 `HTTP 403` 空体或业务风控码 `{"code": 405, "message": "活动火爆"}`，或强依赖已停服的外部 H5ST 签名服务。
- **运行时环境不兼容**：上游早期脚本在新版 Node.js（v24）与 `jsdom@31+` 环境下因 `ResourceLoader` 移除、默认 UA 过于老旧及缺少防御性判空而直接崩溃。
- **高风险脚本混杂**：多库混拉容易夹杂自动评价、自动清理购物车、批量取关等易触发账号异常或非预期变更的脚本，且不同上游库存在同名依赖冲突（如 `jdCookie.js`、`USER_AGENTS.js`、`utils/Rebels_jdCommon.js` 等）。

本项目基于 **自建青龙面板测试环境（Qinglong v2.25.0 / Node.js v24.24.0 / Python 3.11.18）**，对汇聚自 4 个上游开源仓库的 **202 项原始任务** 进行了逐一实测运行、网络出口排查、抓包诊断与代码级修复：
- **淘汰 168 项** 不可用/过期/强风控/死依赖任务（淘汰率 **83.2%**）；
- **精选并修复保留 34 项** 经实测通过的核心可用任务（全部 34 项实测干跑零 `403`/`405`/缺依赖报错）；
- 采用 **按上游分目录隔离（`faker3/`、`feverrun/`、`ck-check/`）** 的单仓零冲突架构，完整打包各子目录配套公共依赖库，支持一条 `ql repo` 订阅一键拉取即用。

---

## 2. 一键接入青龙面板

### 方式一：命令行订阅（`ql repo`）

在自建青龙面板实例的容器终端内执行以下命令即可一键拉取本仓库（含全部 34 项任务及对应子目录公共依赖库）：

```bash
ql repo https://github.com/zhonglouisweiwei/qinglong-jd-curated.git "(^|/)(faker3|feverrun|ck-check)/(jd_|jx_|jr_|jddj_)[^/]*\.(js|py)$" "activity|backUp|jd_gitfix|jd_indeps|jd_deps" "(^|/)(jd[^_]|USER|JS_USER|function|utils|sendNotify|notify|ql|msg|common)" "main" "js py"
```

> **提示**：由于本仓库采用子目录隔离避免同名依赖冲突，依赖文件正则必须使用 `(^|/)jd[^_]` 而非传统的 `^jd[^_]`，以确保青龙面板准确同步子目录内的 `jdCookie.js`、`USER_AGENTS.js`、`function/`、`utils/` 与通知模块。若部署环境无法直连 GitHub，请在青龙面板订阅配置中填写自备代理地址或合规加速前缀。

---

### 方式二：Web UI「订阅管理」可视化配置

登录青龙面板 Web 管理后台，进入 **订阅管理 -> 创建订阅**，参照下表填写参数：

| 配置项 | 推荐填写值 | 说明 |
| :--- | :--- | :--- |
| **名称** | `qinglong-jd-curated` | 自定义订阅名称 |
| **类型** | `公开仓库` | 对应本公开 GitHub 仓库 |
| **链接** | `https://github.com/zhonglouisweiwei/qinglong-jd-curated.git` | 仓库克隆地址 |
| **定时类型** | `crontab` | 定时拉取更新 |
| **定时规则** | `25 5,17 * * *` | 建议每日同步 1–2 次 |
| **白名单** | `(^\|/)(faker3\|feverrun\|ck-check)/(jd_\|jx_\|jr_\|jddj_)[^/]*\.(js\|py)$` | 精确匹配 3 个隔离目录下的 34 项精选任务 |
| **黑名单** | `activity\|backUp\|jd_gitfix\|jd_indeps\|jd_deps` | 排除非任务维护脚本 |
| **依赖文件** | `(^\|/)(jd[^_]\|USER\|JS_USER\|function\|utils\|sendNotify\|notify\|ql\|msg\|common)` | 完整同步子目录公共依赖库与通知模块 |
| **分支** | `main` | 主分支 |
| **文件后缀** | `js py` | 识别 JS 与 Python 脚本 |
| **自动添加 / 删除任务** | `开启` | 保持定时任务与本仓库清单一致 |
| **代理** | 按网络环境选填 | 仅用于拉取 Git 仓库；任务执行阶段建议直连国内网络 |

---

## 3. 原始 202 项任务上游溯源

本仓库的 202 项原始筛选基线汇总自以下 4 个开源上游仓库（所有原始脚本版权均归属原仓库作者）：

| 上游仓库 | 仓库地址 | 原始任务数 | 最终保留 | 淘汰数量 | 原始覆盖定位 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `feverrun/my_scripts` | https://github.com/feverrun/my_scripts | 124 | **14** | 110 | 品牌/签到、资产统计及大量 ISV 店铺营销脚本 |
| `shufflewzc/faker3` | https://github.com/shufflewzc/faker3 | 60 | **19** | 41 | 京东日常签到领豆、金融权益、种豆得豆及资产变动核心任务 |
| `curtinlv/JD-Script` | https://github.com/curtinlv/JD-Script | 17 | **0** | 17 | 早期 Python 活动补充库（2021–2022 历史活动，全库失效已整库剔除） |
| `caodapengrom/jd-ck-check` | https://github.com/caodapengrom/jd-ck-check | 1 | **1** | 0 | 双接口防误杀 `JD_COOKIE` 有效性检测脚本 |
| **合计** | — | **202** | **34** | **168** | **保留率 16.8% / 淘汰率 83.2%** |

---

## 4. 全量实测筛选标准与淘汰原因统计

在排除代理出口污染与 DNS 劫持（确认直连国内电信网络且核心域名均解析至国内真实节点）的前提下，我们对全部 **202 项任务** 逐一执行静态检查、依赖加载与真实接口响应验证，共计 **淘汰 168 项**，精确归因分布如下：

| 淘汰类别 | 淘汰数量 | 占淘汰总数比 | 技术根因与实测说明 |
| :--- | :---: | :---: | :--- |
| **ISV 店铺营销域停服 / 无效活动** | **72** | 42.9% | 依赖 `*.isvjcloud.com`、`lzkj`、`cjhy`、`txzj`、`gzsl`、`jinggeng`、`jingyun`、`loreal` 等店铺营销网关；实测大量域名 DNS 不存在、根路径 `302` 跳首页、网关返回 `HTTP 404/405/504`，且 `isvObfuscator` 接口稳定 `HTTP 403` |
| **顽固 `HTTP 403` / WAF 强签名封控** | **31** | 18.5% | `activities_platform`、`searchFollows`、`queryFollowProduct` 等接口已强制升级 App 原生 `x-api-eid-token` 与设备风控校验；实测升级至 2026 新版 iPhone UA 后仍稳定返回 `HTTP 403` 空体 |
| **缺失闭源模块 / 死外置服务 / 冗余副本** | **27** | 16.1% | 缺失闭源 `ds` 模块（`jd_dplh*`）、强依赖已停服外部 H5ST/签名服（`jd_try`）、单账号无效互助脚本、重复副本、非京东脚本（如误混入的快手脚本）及高风险死脚本（`jd_AutoEval` 等） |
| **业务码 `405` 强风控与接口下线 (`404`/`302`)** | **21** | 12.5% | 京东 `api.m.jd.com` 对 `signed_wh5` / `SecKill2020` 等接口返回 HTTP 200 但业务 JSON 为 `{"code": 405, "message": "活动火爆"}`（升级 UA 与本地 H5ST 4.7 仍无法绕过），以及已彻底下线的历史活动接口 |
| **`curtinlv/JD-Script` 历史遗留死库** | **17** | 10.1% | 2021–2022 一次性过期活动，依赖已失效代理镜像与缺失模块，后端接口返回 `code: 2`（API 不存在），整库移除 |
| **淘汰合计** | **168** | **100.0%** | 仅保留 34 项实测健康、低噪音任务 |

> **高风险与敏感操作治理原则**：
> - 涉及自动评价、批量取关、修改购物车且接口已失效的高风险脚本（如 `jd_AutoEval.js`、`jd_unFollow.js`、`jd_unGoods.js`、`jd_OnceApply.js`）均已彻底删除；
> - 少数接口仍正常的按需工具脚本（`jd_clean_coupon.js`、`jd_cleanCartAll.js`、`jd_evaluate.js`、`jd_prices.js`）在本仓库内统一将默认 Cron 锁定为 **手动占位表达式（`2 2 29 2 *` / `1 1 1 1 *`）**，并在说明中标注为“默认建议禁用、仅按需手动触发”，避免误清购物车或误触发评价。

---

## 5. 内置兼容性修复与环境变量说明

### 5.1 本仓库已内置的工程化修复

1. **2026 新版 UA 适配与动态读取**：
   - 更新 `faker3/USER_AGENTS.js` 与 `feverrun/USER_AGENTS.js`，将过于陈旧的 `jdapp 10.x/11.x` 默认 UA 升级至 `jdapp 15.x / 14.x`，并优先支持从环境变量 `JD_USER_AGENT` 覆盖。
2. **`jsdom@27` `ResourceLoader` 兼容说明**：
   - 实测 `jsdom@31.x` 移除了 `jsdom.ResourceLoader` 并在 Node v24 下导致 `jd_jrddzjd.js`、`jd_jrttlqy.js`、`jd_wduoyu.js` 崩溃或超时；在测试环境中将 `jsdom` 固定为 **`jsdom@27.4.0`** 后全部 2 秒内正常执行退出。
3. **本地 H5ST 签名降级兜底（`JD_H5ST_STATE="false"`）**：
   - 配合环境变量 `JD_H5ST_STATE="false"`，强制 `Rebels_H.js` 使用内置本地 H5ST 签名逻辑，彻底规避外置签名服停服导致的请求返回 `null` 与卡死问题（修复 `jd_bean_home.js`、`jd_plantBean_friend.js`）。
4. **脚本级 Bug 与定时错峰修复**：
   - 修复 `feverrun/jd_bean_change_plus.js` 中 `isLoginByX1a0He()` 漏设 `$.isLogin = true` 导致误判未登录的问题；
   - 修复 `faker3/jd_daka_bean.js` 尾部 `Env.done()` 硬编码 `process.exit(1)` 导致青龙恒报运行失败的问题；
   - 为原先缺少 Cron 头部注释导致并发撞车的 4 个脚本（`jd_beanTask.js`、`jd_3c_signtask.js`、`jd_guagua.js`、`jd_market_signtask.js`）补充了错峰 10 分钟间隔的头部 Cron 声明，并将 `jd_wyw_ff.js` 从每日 8 次降频为每日 2 次（`36 9,18 * * *`）。

### 5.2 推荐青龙 `config.sh` / 环境变量配置

在自建青龙面板的 **环境变量** 或 `config.sh` 中推荐配置以下参数（注意妥善保管凭据，切勿泄露）：

```bash
# 1. 避免任务执行阶段被全局代理污染，确保京东业务接口直连
unset http_proxy https_proxy ALL_PROXY HTTP_PROXY HTTPS_PROXY all_proxy
export NO_PROXY="*.jd.com,*.3.cn,*.jingxi.com,*.isvjcloud.com,*.jdpay.com,127.0.0.1,localhost"
export no_proxy="$NO_PROXY"

# 2. 关闭已失效的外部 H5ST 签名服务，启用内置本地签名引擎
export JD_H5ST_STATE="false"

# 3. 可选：指定新版移动端 UA（脚本会自动读取）
# export JD_USER_AGENT="jdapp;iPhone;15.1.0;;;M/5.0;..."
```

| 环境变量名 | 示例值 | 必填 | 用途说明 |
| :--- | :--- | :---: | :--- |
| `JD_COOKIE` | `pt_key=xxx;pt_pin=xxx;` | 是 | 账号会话凭据（在青龙面板「环境变量」中安全配置） |
| `JD_H5ST_STATE` | `false` | 强烈推荐 | 禁用失效外置签名接口，强制走本地 H5ST 签名 |
| `NO_PROXY` | `*.jd.com,*.3.cn,*.jingxi.com,*.isvjcloud.com,*.jdpay.com,127.0.0.1,localhost` | 推荐 | 防止代理环境变量污染京东接口出口 |

---

## 6. 最终保留可用任务完整清单（共 34 项）

以下 34 项任务均在测试环境中逐一验证通过（其中 30 项为日常/按需活跃任务，4 项敏感工具脚本默认采用手动占位 Cron 且建议在面板保持禁用、仅按需手动执行）：

### 6.1 签到领豆（15 项）

| 脚本路径 | 任务名称 | 默认 Cron | 上游来源 |
| :--- | :--- | :--- | :--- |
| `faker3/jd_daily.py` | 京东每日综合签到领豆 (Py) | `23 6,14 * * *` | `shufflewzc/faker3` |
| `faker3/jd_daka_bean.js` | 京东打卡领豆 | `39 7 * * *` | `shufflewzc/faker3` |
| `faker3/jd_bean_home.js` | 京东升级赚京豆 | `34 7,18 * * *` | `shufflewzc/faker3` |
| `faker3/jd_hssign.js` | hs每日签到 | `15 8 * * *` | `shufflewzc/faker3` |
| `faker3/jd_yssign.js` | ys每日签到 | `20 9 * * *` | `shufflewzc/faker3` |
| `faker3/jd_qy_sign.js` | 京东权益中心签到 | `21 10 * * *` | `shufflewzc/faker3` |
| `faker3/jd_xsjx.js` | 限时京喜 | `38 7,19 * * *` | `shufflewzc/faker3` |
| `faker3/jd_sldraw.js` | SL任务抽奖合集 | `1 1 1 1 *`（按需） | `shufflewzc/faker3` |
| `faker3/jd_luckyDraw.js` | 幸运抽奖 | `1 1 1 1 *`（按需） | `shufflewzc/faker3` |
| `feverrun/jd_bean_sign.js` | 多合一签到 | `38 5 * * *` | `feverrun/my_scripts` |
| `feverrun/jd_beanTask.js` | 升级赚京豆 | `12 11 * * *` | `feverrun/my_scripts` |
| `feverrun/jd_3c_signtask.js` | 3C每日签到 | `22 11 * * *` | `feverrun/my_scripts` |
| `feverrun/jd_guagua.js` | 刮刮卡 | `32 11 * * *` | `feverrun/my_scripts` |
| `feverrun/jd_market_signtask.js` | 京东超市-签到任务赚汪贝 | `42 11 * * *` | `feverrun/my_scripts` |
| `feverrun/jd_msDraw.js` | 秒送抽奖 | `2 2 2 2 2`（按需） | `feverrun/my_scripts` |

### 6.2 农场萌宠与互动养成（5 项）

| 脚本路径 | 任务名称 | 默认 Cron | 上游来源 |
| :--- | :--- | :--- | :--- |
| `faker3/jd_plantBean.js` | 种豆得豆任务 | `21 7-21/2 * * *` | `shufflewzc/faker3` |
| `faker3/jd_plantBean_friend.js` | 种豆得豆收取好友营养液 | `1 8,14,20 * * *` | `shufflewzc/faker3` |
| `feverrun/jd_wyw_ff.js` | 玩一玩-翻翻乐 | `36 9,18 * * *` | `feverrun/my_scripts` |
| `feverrun/jd_wyw_exchange.js` | 玩一玩-兑换奖品 | `2 2 29 2 *`（按需） | `feverrun/my_scripts` |
| `feverrun/jd_wyw_worldCup.js` | 玩一玩-奖票竞猜 | `2 2 29 2 *`（按需） | `feverrun/my_scripts` |

### 6.3 金融 / 权益与资产统计（7 项）

| 脚本路径 | 任务名称 | 默认 Cron | 上游来源 |
| :--- | :--- | :--- | :--- |
| `faker3/jd_jrddzjd.js` | 京东金融-天天赚京豆 | `41 8,16 * * *` | `shufflewzc/faker3` |
| `faker3/jd_jrttlqy.js` | 京东金融-天天领权益 | `19 9,15 * * *` | `shufflewzc/faker3` |
| `faker3/jd_wduoyu.js` | 多投多赚 | `29 2 29 2 *`（按需） | `shufflewzc/faker3` |
| `faker3/jd_pkabeans.js` | 礼品卡领豆 | `11 11 29 2 *`（按需） | `shufflewzc/faker3` |
| `faker3/jd_bean_change.js` | 京东资产与京豆变动统计 | `48 21 * * *` | `shufflewzc/faker3` |
| `feverrun/jd_bean_change_plus.js` | 京东资产变动 | `2 2 29 2 *`（按需） | `feverrun/my_scripts` |
| `feverrun/jd_bean_info.js` | 京豆详情统计 | `2 2 29 2 *`（按需） | `feverrun/my_scripts` |

### 6.4 保活检测与按需手动工具（7 项）

| 脚本路径 | 任务名称 | 默认 Cron | 上游来源 |
| :--- | :--- | :--- | :--- |
| `ck-check/jd_ck_check.py` | JD Cookie 双接口防误杀检测 | `13 7,19 * * *` | `caodapengrom/jd-ck-check` |
| `faker3/jd_mall.js` | 浏览商品保活 | `0 9,16 * * *` | `shufflewzc/faker3` |
| `faker3/jd_proxy_check.js` | 代理检测 | `2 2 29 2 *`（按需） | `shufflewzc/faker3` |
| `faker3/jd_clean_coupon.js` | 删除优惠券 *(建议禁用/按需手动)* | `1 1 1 1 *` | `shufflewzc/faker3` |
| `feverrun/jd_cleanCartAll.js` | 清理购物车 *(建议禁用/按需手动)* | `2 2 29 2 *` | `feverrun/my_scripts` |
| `feverrun/jd_evaluate.js` | 带图评价 *(建议禁用/按需手动)* | `2 2 29 2 *` | `feverrun/my_scripts` |
| `feverrun/jd_prices.js` | 京东保价 *(建议禁用/按需手动)* | `2 2 29 2 *` | `feverrun/my_scripts` |

---

## 7. 推荐环境依赖与目录结构

### 7.1 推荐运行环境依赖

测试环境实测验证通过的基础版本：`Qinglong v2.25.0`、`Node.js v24.24.0`、`Python 3.11.18`。

#### NodeJs 依赖（青龙面板 -> 依赖管理 -> NodeJs）
```text
axios
big-integer
cheerio
crc
crypto-js
date-fns
dotenv
form-data
global-agent
got@11.8.6
http-cookie-agent
https-proxy-agent
iconv-lite
js-base64
jsdom@27.4.0
moment
png-js
prettytable
qs
sharp
tough-cookie
ts-md5
tslib
tunnel
ws
```
> **重要**：请务必固定安装 **`jsdom@27.4.0`** 与 **`got@11.8.6`**，避免新版破坏性变更导致部分金融类与签名类脚本报错。

#### Python3 依赖（青龙面板 -> 依赖管理 -> Python3）
```text
requests
Pillow
ping3
jieba
aiohttp
pycryptodome
lxml
curl_cffi
```

#### Linux 依赖（Alpine / 青龙面板 -> 依赖管理 -> Linux）
```text
jq
curl
py3-lxml
libxml2-dev
libxslt-dev
jpeg-dev
zlib-dev
gcc
musl-dev
```

### 7.2 仓库目录结构（零冲突隔离设计）

```text
qinglong-jd-curated/
├── README.md
├── LICENSE
├── faker3/                  # shufflewzc/faker3 精选 19 项任务及独立配套依赖
│   ├── jd_*.js / jd_daily.py
│   ├── jdCookie.js
│   ├── USER_AGENTS.js
│   ├── ql.js
│   ├── sendNotify.js
│   ├── notify.py
│   ├── function/            # 独立 function 签名与工具库
│   └── utils/               # 独立 utils / Rebels 模块
├── feverrun/                # feverrun/my_scripts 精选 14 项任务及独立配套依赖
│   ├── jd_*.js
│   ├── jdCookie.js
│   ├── USER_AGENTS.js
│   ├── JS_USER_AGENTS.js
│   ├── ql.js
│   ├── sendNotify.js
│   └── utils/               # 独立 utils / proenv 模块
└── ck-check/                # caodapengrom/jd-ck-check Cookie 双接口防误杀检测
    ├── jd_ck_check.py
    └── notify.py
```

---

## 8. 致谢、免责声明与开源协议

### 上游致谢
本仓库仅做实测筛选、依赖隔离与兼容性维护，所有原始脚本核心逻辑均来源于社区开源贡献，特此致谢：
- [shufflewzc/faker3](https://github.com/shufflewzc/faker3)
- [feverrun/my_scripts](https://github.com/feverrun/my_scripts)
- [curtinlv/JD-Script](https://github.com/curtinlv/JD-Script)
- [caodapengrom/jd-ck-check](https://github.com/caodapengrom/jd-ck-check)

### 免责声明
1. **仅供技术学习与接口兼容性研究**：本仓库所有脚本、文档及兼容性补丁仅用于定时调度架构学习、Node.js/Python 运行时适配研究与 HTTP 接口兼容性分析，严禁用于任何商业用途或违反目标平台服务条款的自动化滥用行为。
2. **风险自负**：任何使用本仓库代码所导致的账号风控、权益变更或其他后果均由使用者自行承担，维护者不承担任何直接或间接责任。
3. **凭据安全**：请务必妥善保管本地 `JD_COOKIE` 及通知渠道密钥，切勿提交至任何公开仓库或第三方日志平台。
4. **侵权与移除**：若原仓库作者或相关权利方认为本整理仓库存在不妥，请通过 GitHub Issue 联系，我们将第一时间配合处理。

### 开源协议
本项目依据 [MIT License](LICENSE) 开源（各上游组件保留其原有版权与许可声明）。
