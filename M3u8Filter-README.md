<div align="center">

<img src="https://scriptcat.org/api/v2/resource/image/99FygmVywJp1O0gn" width="120" alt="M3U8 广告过滤器" />

# 自嘲熊帮你清广告 - 404小岛

**拦截 m3u8 播放列表，删除插播广告片段 —— 6 种删除策略 + 2 种修复**

[![Version](https://img.shields.io/badge/version-2.0.0-3fd9b8?style=flat)](#)
[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)](https://github.com/whyyy-404/video_freevip/blob/main/LICENSE)
[![脚本猫](https://img.shields.io/badge/%E8%84%9A%E6%9C%AC%E7%8C%AB-%E7%82%B9%E5%87%BB%E5%AE%89%E8%A3%85-3fd9b8?style=flat)](https://scriptcat.org/zh-CN/script-show-page/9073)
[![Greasy Fork](https://img.shields.io/badge/Greasy%20Fork-%E7%82%B9%E5%87%BB%E5%AE%89%E8%A3%85-ffa64d?style=flat)](https://greasyfork.org/zh-CN/scripts/605297)


[两种用法](#-两种用法) · [6 种策略](#-6-种删除策略) · [调试](#-调试) · [主项目](https://github.com/whyyy-404/video_freevip/blob/main/README.md)

</div>

***

## 📖 它做什么

采集站 / 影视站的 m3u8 播放列表里常插播广告（5~30 秒短片段，路径与正片不同）。
直接播放会看到广告。

本脚本劫持页面的 **XHR / fetch**，在播放器拿到数据之前把广告片段删掉，
播放器读到的是干净列表 —— 播放无缝，用户无感。

### 访客人数：
<img src="https://count.getloli.com/@M3U8广告过滤器?theme=rule34" alt="如果您无法看到此内容，请刷新页面。">

---

## 🔧 两种用法

| 用法 | 生效范围 | 怎么装 |
| --- | --- | --- |
| **主脚本内嵌** | 采集源播放 + 解析接口播放，**都生效** | 装 [vip-video.user.js](https://github.com/whyyy-404/video_freevip/blob/main/vip-video.user.js) 即可，不用额外装 |
| **独立安装** | 所有页面和 iframe 都生效 | [脚本猫](https://scriptcat.org/zh-CN/script-show-page/9073) / [Greasy Fork](https://greasyfork.org/zh-CN/scripts/605297) / [GitHub 直装](https://github.com/whyyy-404/video_freevip/raw/main/M3u8Filter.user.js) |

### 主脚本是怎么覆盖到解析接口的？

主脚本的 `@match` 是 `*://*/*`，脚本管理器会把它注入到**每一个 frame**，包括解析接口那种第三方跨域 iframe：

```
爱奇艺页面（顶层）
  └── <iframe src="https://art.txnp.cn/...">   ← 解析接口的播放器在这儿
        └── 主脚本也被注入进来了（脚本管理器行为，不受同源策略限制）
              └── 检测到自己在 iframe 里 → 注入本过滤器 → 退出
```

顶层页面里，主脚本负责面板、按钮、菜单这些；iframe 里只做「注入过滤器」这一件事。

**⇒ 所以装一个主脚本就够了，解析接口的广告也能过滤。**

**⇒ 如果某个接口站点有严格 CSP（`script-src` 白名单）挡住了内联 `<script>`，那个站点的过滤会失效。这种情况下单独装本脚本可以兜底 —— 脚本管理器的注入走扩展通道，不受 CSP 限制。**

### 会重复过滤吗？

不会。脚本开头有两道判断：

```js
// ① 只处理 HTML 文档
if (document.contentType && document.contentType !== 'text/html') return;

// ② 每个 frame 只跑一次
if (window.__M3U8F_LOADED__) return;
window.__M3U8F_LOADED__ = true;
```

每个页面 / iframe 只会执行一次，先加载的赢，后加载的直接退出。

### 为什么排除了那么多站点？

本脚本对**所有**页面生效，但视频站自己（爱奇艺、腾讯、优酷…）、网盘、邮箱、代码托管这些地方既没有采集源的 m3u8，也没有必要劫持它们的请求。排除掉可以省掉每个页面一次脚本解析开销，也避免在无关站点上留痕迹。

当前排除范围：主流视频站 13 个、网盘/云盘 9 个、邮箱 3 个、脚本站/GitHub 4 个、内网地址 5 段。

---

## 🎯 8 种删除策略

| # | 策略 | 原理 | 触发条件 |
| --- | --- | --- | --- |
| ① | **标记型** | 删除 `# ppvod-ad-injected` 之后紧跟的整段广告 | 有广告标记 |
| ② | **占比型** | 按路径前缀分组，占比 < 34% 的视为广告 | 带 4 道保险 |
| ③ | **不连续段型** | 夹在两处 `DISCONTINUITY` 之间的整秒短片段 | 默认关闭 |
| ④ | **双路径型** | 只有两条路径时，总时长短的那条视为广告 | 时长比 ≥ 3 倍 |
| ⑤ | **时长众数型** | 与正片时长众数不符的片段 | 众数占比 ≥ 95% |
| ⑥ | **URL 长度众数型** | 与正片地址长度众数不符的片段 | 众数占比 ≥ 78.9% |
| ⑦ | **重复广告块** | 块内 4~6 片、总长 ≤ 25s，且同一段内容在整集里重复出现 | 默认开启 |
| ⑧ | **签名白名单** | ts 地址带签名参数（`key`/`sign`/`token` 等）的算正片，不带的算广告 | **默认关闭** |

### ① 标记型

```m3u8
# ppvod-ad-injected v1        ← 广告标记
#EXT-X-DISCONTINUITY
#EXTINF:4,
/ad/xxx.ts
...
#EXT-X-DISCONTINUITY          ← 广告段结束
#EXTINF:4,
/正片/xxx.ts
```

**⇒ 从标记行到下一个「后面跟着 `#EXTINF` 的 `DISCONTINUITY`」全部删除。**

### ② 占比型

```
正片：/20261003/84_9109598f/  → 713 个片段（96.2%）
广告：/ad/20261003/            →  28 个片段（ 3.8%）
⇒ 删除占比 < 34% 的路径
```

**四道保险：**
1. 最多路径占比必须 > 66%
2. 路径种类数 < 片段总数 × 66%
3. 要删的片段数 ≤ 要留的片段数
4. 白名单里的路径跳过

### ③ 不连续段型（默认关闭）

**⇒ 连续 5 个以上、时长都是整数秒（2~6s）、且夹在两处 `DISCONTINUITY` 之间。**

**⇒ 因为有些正片也符合这个特征，所以默认关闭。**

### ④ 双路径型

```
路径 A：1200s（正片）
路径 B：  60s（广告）
⇒ 时长比 20 倍 ≥ 3 倍 ⇒ 删除 B
```

**⇒ 只在恰好 2 条路径时生效，3 条以上交给策略 ②。**

### ⑤ 时长众数型

```
正片：4.000000s × 950 个
广告：3.000000s × 12 个、1.760000s × 5 个
⇒ 众数占比 98.2% ≥ 95% ⇒ 删除非众数片段
```

**⇒ 首尾片段永不删（防止误删片头片尾）。**

### ⑥ URL 长度众数型

```
正片：/xxx/b8143e816b8000001.ts（长度 26）
广告：/ad/20261003/hd/xxx.m3u8.ts（长度 34）
⇒ 众数占比 92.4% ≥ 78.9% ⇒ 删除非众数长度的片段
```

### ⑦ 重复广告块

**⇒ 同一段广告在整集里被插了 2~3 次，每次的 `.ts` 文件名完全一样。**

```m3u8
#EXT-X-DISCONTINUITY
#EXTINF:2.93,
.../hls/tFQBHTJW.ts        ┐
#EXTINF:2.93,              │ 广告块（6 片 / 17.6 秒）
.../hls/3TKXvMGl.ts        │
#EXTINF:2.94,              │
.../hls/TV3Ik218.ts        ┘
#EXT-X-DISCONTINUITY
...（正片）

#EXT-X-DISCONTINUITY
#EXTINF:2.93,
.../hls/tFQBHTJW.ts        ┐ 同一段广告，
#EXTINF:2.93,              │ 文件名一模一样
.../hls/3TKXvMGl.ts        │
#EXTINF:2.94,              │
.../hls/TV3Ik218.ts        ┘
#EXT-X-DISCONTINUITY
```

**⇒ 触发条件（四条全满足）：**

| # | 条件 |
|---|---|
| 1 | 块内片段数 **4~6** |
| 2 | 块总时长 **≤ 25 秒** |
| 3 | 总时长**不在** `[18, 19)` 区间（正片单段常落这里）|
| 4 | 该块的 `.ts` 文件名序列**在整集里出现 ≥ 2 次** 或 带填充值特征 |

**⇒ 为什么这条管用：**同一段内容重复出现，只可能是广告或片头回顾，不会是正常正片。

**⇒ 补充判据「填充值」：**部分采集站生成假时长时，小数部分会有连续重复数字（如 `19.6333` / `19.6667`）。这种块即使只出现一次也判定为广告。

**⇒ 默认开启，可用 `filterM3U8(文本, { useDupAd: false })` 关掉。**

### ⑧ 签名白名单（默认关闭）

**⇒ 正片的 ts 地址通常带防盗链签名，广告的 ts 往往是裸地址。**

```m3u8
# 正片：带 ?key= 签名
https://cdn.example.com/videos/20261121/abc.ts?key=014620e34fca...

# 广告：裸地址，没有任何查询参数
https://ad.example.net/20261121/xxx/1000kb/hls/JZf1wxKw.ts
```

**⇒ 认哪些参数名（大小写不敏感）：**

| 参数 | 说明 |
|---|---|
| `key` | 最常见（`?key=xxx`）|
| `auth_key` / `video_key` 等 | 任何 `xxx_key` 形式 |
| `sign` | 签名 |
| `token` | 令牌 |
| `vkey` | 视频密钥 |
| `sk` | secret key |
| `expires` | 过期时间 |
| `version` | 版本 |

**⇒ 不认 `monkey` 这类没有下划线分隔的同名尾巴，避免误伤。**

**⇒ 四道保险：**

| # | 保险 |
|---|---|
| 1 | 片段数 ≥ 10 |
| 2 | 不带签名的必须 > 0（否则没东西删）|
| 3 | 带签名的必须是不带的 **2 倍以上** |
| 4 | 要删的不超过总数的一半 |

**⇒ 为什么默认关闭：**

**⇒ 现有策略②（占比型）已经能覆盖大多数广告。策略⑧ 针对的是另一类情况：广告与正片路径前缀相同，此时策略② 分不出来，只能靠签名参数区分。**

**⇒ 打开方式（控制台）：**

```javascript
// 单次测试
__M3U8F__.filterM3U8(文本, { useSignatureWhitelist: true })

// 或在劫持时生效（需要自己改 handleText 的调用）
```

**⇒ 实测数据（某解析接口，单集样本）：**

| 项 | 值 |
|---|---|
| 片段总数 | 693 |
| 带 `?key=` 签名 | **687（99.1%）** |
| 不带签名 | **6（0.9%）** |
| 不带签名的 6 个 | 6 个广告片段（`askutrc5ss.com`，合计 17.64 秒）|
| 策略⑧ 预判 | ✅ 会删除这 6 个 |

**⇒ 与策略② 的分工：策略② 按路径前缀分组判断，策略⑧ 按签名参数判断，两者看的是不同维度。当广告与正片路径前缀相同时，策略② 分不出来，策略⑧ 仍可能识别。**

---

## ⚡ 全局熔断

**⇒ 整集只有 1 组路径前缀时（说明没有换 CDN、没有分广告目录），直接跳过所有策略。**

**⇒ 为什么：**后面的策略要么需要 ≥2 组前缀才能比较（②④），要么需要 `DISCONTINUITY`（③⑦），单组情况下全都是空转。**

**⇒ 例外：策略⑧ 开着的时候不熔断** —— 它不看路径分组，单组时照样有效（广告可能混进正片同一个目录）。

**⇒ 效果：693 片段的 m3u8 能省掉一次完整解析。**

---

## 🔨 2 种修复

| # | 修复 | 作用 |
| --- | --- | --- |
| 修复 1 | **孤儿行修复** | 删除广告后残留的孤立 `#EXTINF`（没有对应地址行） |
| 修复 2 | **元数据修正** | 重算 `#EXT-X-TARGETDURATION`、补 `#EXT-X-ENDLIST` |

**⇒ 这两步默认开启，防止删除后播放器卡顿 / 跳片。**

---

## 🧩 原生 HLS 接管（2.0.0）

**⇒ 解决的场景**：网页 `<video src="xxx.m3u8">` 由浏览器媒体管线直接请求，不经过 XHR / fetch，原来的拦截看不到。

**⇒ 做法**：

```
hook HTMLMediaElement / HTMLSourceElement 的 src setter
+ Element.setAttribute('src')
+ MutationObserver（innerHTML 拼出来的 video/source）
  ↓
自己 fetch 清单文本（5 秒超时）
  ↓
filterM3U8 → 没删任何片段 → 放弃，保持原生
  ↓
删了 → 相对 URI 改成绝对 → data URL → hls.js loadSource + attachMedia
```

**⇒ master 清单**（含 `#EXT-X-STREAM-INF`）：先查最多 3 路子清单，有一路能删广告才接管；子清单都没删掉就跳过、保持原生。接管后 hls.js 拉取子清单时同样会过滤。

**⇒ 不接管的情况**（交回浏览器原生）：

- 直播清单（没有 `#EXT-X-ENDLIST`）
- SAMPLE-AES / DRM
- 清单里没删掉任何片段
- master 清单的子清单（最多查 3 路）都没有可删的广告
- fetch 清单失败（跨域没 CORS、超时）
- hls.js 加载失败（页面 CSP、CDN 不通）
- hls.js 不支持 MSE

**⇒ 接管后如果 hls.js 报致命错误：销毁实例、还原原 src、调用 load()，交回原生播放（广告保留，不弄坏播放）。**

**⇒ hls.js 按需加载**：检测到原生 m3u8 才加载（gcore.jsdelivr.net → fastly.jsdelivr.net → unpkg 兜底）；页面已有 `window.Hls` 就直接用。

**⇒ 调试**：`__M3U8F__.takeoverStats()` 看 `{ takeovers, fails, skipped }`；`__M3U8F__.takeover(false)` 临时关闭接管。

---

## ⚠️ 限制

**⇒ 两类播放方式都覆盖（2.0.0 起）：**

```
✅ 播放器用 hls.js / video.js / Artplayer / DPlayer → 走 XHR/fetch → 能拦
✅ 网页 <video src="xxx.m3u8"> → 原生 HLS → src 钩子 + hls.js 接管 → 能拦（需满足接管条件）
❌ 直接打开 .m3u8 链接 → 页面里没有 video 元素 → 拦不到
```

### URL 识别规则（v1.0.4 起）

**⇒ 以前只认 `.m3u8` 后缀，会把「假扩展名」的播放列表整个漏掉（实测 TXNQ 的 `/qcb/play.php/<base64>` 就是这种）。现在按三条规则识别：**

| # | 规则 | 例子 |
|---|---|---|
| ① | 标准后缀 | `.../index.m3u8`、`.../index.m3u8?token=1` |
| ② | 假扩展名的播放列表端点 | `.../play.php/<base64>`、`.../playlist.php?id=` |
| ③ | 参数声明格式 | `...?type=m3u8`、`...?format=m3u8` |

**⇒ 这三条只是「要不要检查内容」的门票，真正动手前还有一道内容检查：响应必须以 `#EXTM3U` 开头。**

**⇒ 所以就算 URL 猜错了也不会误删 —— 有的接口（比如 TXNQ 的 `play.php`）返回的其实是 MP4，只是 `Content-Type` 谎报成 `application/vnd.apple.mpegurl`，这种情况会被内容检查挡掉。**

**⇒ 为什么「直接打开 .m3u8 网址」看不到效果：**

| 做法 | 谁在发请求 | 过滤器能看到吗 |
|---|---|---|
| 采集源 / 网页播放器 | 页面里的 **JS**（`fetch` / `XHR`）| ✅ 能 |
| 地址栏输入 m3u8 | **浏览器内核**（导航请求）| ❌ 完全看不到 |

**⇒ 打个比方：**

```
XHR / fetch    = 页面 JS「打电话点外卖」→ 我们是接线员，能改订单
地址栏打开     = 你「自己走进后厨拿菜」→ 接线员管不着
```

**⇒ 而且那个页面里连播放器都没有，只是一堆文本，就算改也没东西播。**

**⇒ 这不是本脚本的缺陷，是 userscript「XHR/fetch 劫持」这类技术的固有边界 —— 同类的 M3U8 过滤器（包括被参考的 dashu 版本）都一样。**

**⇒ 所以：**

| 场景 | 能过滤吗 |
| --- | --- |
| 采集源播放（hls.js） | ✅ |
| 解析接口播放（第三方播放器） | ✅（XHR/fetch 或原生 HLS 接管）|
| 网页 <video src=m3u8> 原生 HLS | ✅（满足接管条件时，失败自动回退原生）|
| 直接打开 .m3u8 文件 | ❌ |
| hls.js 不可用（部分 Safari/旧浏览器） | ❌（不接管）|

**⇒ 想验证效果，请把 m3u8 地址丢进任意 **hls.js 播放器**，而不是直接在地址栏打开。**

---

## 🐛 调试

**⇒ 控制台可用 `__M3U8F__` 对象：**

```js
// 查看统计
__M3U8F__.stats()
// → { intercepted: 12, filtered: 3, removedTotal: 45 }

// 测试过滤（返回 { text, result }）
__M3U8F__.filterM3U8(m3u8文本)

// 单独测某个策略
__M3U8F__.removeMarkedBlocks(文本)
__M3U8F__.removeMinorityPaths(文本)
__M3U8F__.removeShorterPath(文本)
__M3U8F__.removeByDurationMode(文本)
__M3U8F__.removeByUrlLengthMode(文本)
__M3U8F__.removeDiscontinuityAds(文本)
__M3U8F__.removeDuplicateAdBlocks(文本)   // 策略 ⑦ 重复广告块
__M3U8F__.repairExtinfPairs(文本)
__M3U8F__.fixMetadata(文本)

// 判断某个时长是不是「填充值」（策略 ⑦ 的补充判据）
__M3U8F__.isFillerDuration("19.6333")
// → true（连续 3 型）
__M3U8F__.isFillerDuration("19.600")
// → false（正常时长）

// 解析片段
__M3U8F__.parseSegments(文本)
// → [{ lineIdx, urlLineIdx, dur, url, prefix }, ...]

// 关闭日志
__M3U8F__.debug(false)

// 查看所有命令
__M3U8F__.help()
```

### 日志长什么样

```
[M3U8过滤] 已加载 v1.0.5（XHR + fetch 劫持已就绪）
[M3U8过滤] 拦截 https://xxx.com/playlist.m3u8  → 删除 28 个片段
[M3U8过滤]   · 占比型: 28
[M3U8过滤] 元数据: TARGETDURATION: #EXT-X-TARGETDURATION:4 → #EXT-X-TARGETDURATION:8
```

---

## 🔍 工作原理

### XHR 劫持（关键设计）

**⇒ 用【惰性 getter】而不是 `readystatechange` 监听：**

```js
// ❌ 错误做法：监听 readystatechange
xhr.addEventListener('readystatechange', () => {
    // hls.js 用的是 xhr.onreadystatechange，它比 addEventListener 先执行
    // ⇒ 我们拿到数据时，hls.js 已经读完了
});

// ✅ 正确做法：覆写 responseText 的 getter
Object.defineProperty(xhr, 'responseText', {
    get: function () {
        // 第一次读取时才过滤
        return filtered || original;
    }
});
```

### fetch 劫持

```js
window.fetch = function (input, init) {
    return origFetch.apply(this, arguments).then(resp => {
        // 克隆响应 → 读文本 → 过滤 → 构造新 Response
        return resp.clone().text().then(text => {
            const filtered = handleText(url, text);
            return new Response(filtered, { status: resp.status, headers: resp.headers });
        });
    });
};
```

---

## 🙏 致谢

思路参考 [屏幕前的你](https://github.com/963540817) 大佬的 [dashu](https://github.com/963540817/dashu)。

本脚本在其基础上：

- 改用**逐行解析**（原来用正则整段匹配，容易误删）
- 补充 **ppvod 标记识别**
- 增加**日志**与**可测试接口**（`__M3U8F__`）
- 补充 3 种新策略（双路径 / 时长众数 / URL 长度众数）

**（引用前提：拒绝商业化）**

如认为收录或署名方式仍有不妥，欢迎提 Issue 或直接联系，我会立即调整或移除。

---

## 📄 License

本项目**保留所有权利（All Rights Reserved）**。

未经作者书面许可，禁止复制、修改、分发本脚本任何部分。

完整条款见 [LICENSE](https://github.com/whyyy-404/video_freevip/blob/main/LICENSE)。

---

## 🔗 相关

- [主脚本 README](https://github.com/whyyy-404/video_freevip/blob/main/README.md) —— VIP 追剧神器（解析 + 采集源 + 导航）
- [贡献指南](https://github.com/whyyy-404/video_freevip/blob/main/CONTRIBUTING.md)