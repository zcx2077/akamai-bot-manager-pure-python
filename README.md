# Akamai Bot Manager 纯算（sensor_data / _abck / dvc）

> 纯 Python 完成 Akamai Bot Manager 的 `sensor_data` 编解码、`dvc` id 复算和三条 POST 状态推进，把 `_abck` 从 `-1` 推到 `0`；不经过浏览器，不依赖 Node 补环境。

**关键词 / Keywords**：`Akamai` · `Akamai Bot Manager` · `_abck` · `bm_sz` · `sensor_data` · `dvc` · `反爬` · `pure Python` · `TLS fingerprint` · `build rotation`

## 如果你正在遇到这些问题

- `_abck` 段[1] 一直是 `-1`，拿不到 `0`
- `sensor_data` 解码失败，或 build 一换模板就失效
- 三条 POST 返回 556 / 564 / 576 / 588 / 616
- 明明环境捕获成功，纯算出来的载荷还是被拒
- 一个 IP 前几次能过，后面全变成 `-1`
- UA、payload 内指纹、TLS 指纹三层对不上

## 做了什么

- 纯 Python 实现 `sensor_data` 解码与重编码，按当前 build 的置换表还原和生成载荷，不通过浏览器执行 sensor 脚本。
- 还原因 build 而异的 `dvc` 20 位 id 生成算法（从栈式 VM 字节码反推），并用多个 build 的真实样本交叉验证。
- 处理每次请求都会变化的时间 / 校验字段，按顺序重放 3 条 POST，把 `_abck` 的状态位从 `-1` 推到 `0`。
- 处理 build 轮换：监听 sensor 脚本哈希，变化时重新 capture 模板 / 置换表，失败自动刷新并留冷却。
- 对齐请求头、payload 内指纹字段和 TLS 指纹三层的 UA / 浏览器版本，避免层间不一致。
- 按代理做串行锁 + TTL 缓存，并考虑 IP 信任度会被连续成功请求消耗。

## 实测结果

- 纯算部分（patch + 重算 dvc + encode ×3）约 **7ms**；完整链路（取页面 + 脚本 + 3 条 POST）约 **6.5s**。
- 某交易所找回密码流程实测 `_abck` 状态位从 `-1` 变为 `0`，三条 POST 后通过。
- `dvc` id 算法在 4 个 build 的 **12/12** 真实样本上一致；另一同类变体站点也验证通过（**3/3**）。
- 能区分载荷被拒、build 过期、顺序错误和出口 IP 降级等不同失败形态。

## 思路概览

1. **先拿成功样本**：通过一次真实成功流程捕获当前 build 的模板和置换表。
2. **解码对比**：对比三条载荷，找出时间类字段和每请求变化字段；确认哪些字段可算、哪些沿用模板。
3. **还原算法**：从栈式 VM 字节码反推 `dvc` id 算法，并用跨 build 样本验证。
4. **控制发送节奏**：按三条 POST 的顺序发送，注意保持同一会话串行；记录成功 / 失败响应形态。
5. **处理轮换与 IP 信任**：监听脚本哈希自动刷新模板；每个出口 IP 串行、缓存并控制频率。

## 已知边界

- build 轮换很频繁（几分钟到几十分钟），模板与 build 绑定，需要自动刷新机制。
- IP 信任度是消耗品：单个干净 IP 连续成功数次后成功率下降，需要多出口或控制频率。
- 不同站点可能是不同变体：外壳、置换层、payload 结构可能变化，需要按变体逐项确认。
- 这里只记录思路与指标，不公开核心实现代码、置换表、密钥和可直接复用的成品。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [GeeTest 纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：Akamai 变体判定、sensor_data 编解码、dvc 算法、build 轮换、IP 信任度与并发
- 不公开：核心实现代码、置换表、密钥、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Pure Python Akamai Bot Manager work: `sensor_data` decode/encode, `dvc` id recomputation, and three sequential POSTs to move `_abck` from `-1` to `0` — no browser and no Node env-patching.

**Keywords**: `Akamai` · `Akamai Bot Manager` · `_abck` · `bm_sz` · `sensor_data` · `dvc` · `anti-bot` · `pure Python` · `TLS fingerprint` · `build rotation`

### Problems this work addresses

- `_abck` segment[1] stays at `-1` and never reaches `0`
- `sensor_data` decoding fails, or the template breaks after a build change
- The three POSTs return 556 / 564 / 576 / 588 / 616
- Env capture succeeded, but the pure-Python payload is still rejected
- One IP passes a few times and then drops back to `-1`
- UA, payload fingerprint fields, and TLS fingerprint do not match across layers

### What I did

- Implemented `sensor_data` decoding and re-encoding in pure Python using the permutation table for the current build, without running the sensor script in a browser.
- Reverse-engineered the build-specific 20-character `dvc` id generation algorithm from stack-VM bytecode, and cross-validated it on real samples across multiple builds.
- Handled per-request time and verification fields, replaying three sequential POSTs to move the `_abck` state flag from `-1` to `0`.
- Handled build rotation: monitored the sensor script hash, re-captured templates / permutation tables when it changed, and refreshed automatically on failure with a cooldown.
- Aligned UA / browser versions across request headers, payload fingerprint fields, and TLS fingerprint.
- Added per-proxy serial locks and TTL caching, accounting for IP trust being consumed by consecutive successful requests.

### Results

- Pure calculation (patch + recompute dvc + encode ×3) takes ~**7ms**; the full flow (page + script + 3 POSTs) takes ~**6.5s**.
- On a crypto exchange's password-reset flow, the `_abck` state flag moved from `-1` to `0` after three POSTs.
- The `dvc` id algorithm matched **12/12** real samples across 4 builds; also validated on another similar variant (**3/3**).
- Can distinguish payload rejection, expired build, POST ordering issues, and egress IP degradation.

### Approach

1. **Capture a successful baseline**: run one real successful flow to capture the current build's template and permutation table.
2. **Decode and diff**: compare the three payloads to find time-based and per-request fields; decide which fields are computable and which come from the template.
3. **Recover the algorithm**: reverse the `dvc` id algorithm from stack-VM bytecode and validate it across builds.
4. **Control delivery timing**: send the three POSTs in order on a single session; serialize requests and record response shapes.
5. **Handle rotation and IP trust**: watch the script hash to refresh templates automatically; serialize, cache, and rate-limit per egress IP.

### Known limits

- Builds rotate frequently (minutes to tens of minutes); templates are build-bound and need auto-refresh.
- IP trust is consumable: a clean IP degrades after several consecutive successes; use multiple egresses or lower rates.
- Different sites can be different variants: wrapper, permutation layer, and payload structure may change and need per-variant checks.
- Only approach and metrics are documented here; core implementation code, permutation tables, keys, and ready-to-use end products are not published.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: Akamai variant identification, sensor_data codec, dvc algorithm, build rotation, IP trust and concurrency
- Not shared: core implementation code, permutation tables, keys, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
