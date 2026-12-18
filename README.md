# 番茄小说去广告

拦截番茄小说的穿山甲（Pangle）广告 SDK、广告素材与埋点域名。
**无需 MITM**，不解密任何流量，纯域名层拦截。

## 安装

### Loon

配置 → 插件 → 右上角添加 → 粘贴链接：

```
https://raw.githubusercontent.com/wye40514-max/fanqie-adblock/main/fanqie-adblock.plugin
```

### Surge / Stash / Shadowrocket

模块 → 安装新模块 → 粘贴链接：

```
https://raw.githubusercontent.com/wye40514-max/fanqie-adblock/main/fanqie-adblock.sgmodule
```

## 拦了什么

| 分类 | 规则 | 说明 |
| --- | --- | --- |
| 穿山甲广告 SDK | `pangolin` 关键词、`pglstatp-toutiao{,-b}.com` | 开屏、插屏、激励视频广告的下发通道，拦掉后 SDK 连不上服务器 |
| 广告素材签名域 | `ad-sign.byteimg` 关键词 | 广告图片 / 视频素材 |
| 字节广告 API 子域 | `ads*-normal.zijieapi.com` | 只拦带 `ads` 前缀的子域，不碰主域 |
| 番茄视频广告投放域 | `*novelapp.ixigua.com` | 如听书 / 视频播放异常，删掉这一条 |
| 广告落地页跳转 | `zlink.ugsdk.cn` | |
| 埋点上报 | `i/is/mcs.snssdk.com`、`applog.fqnovel.com`、`mon.toutiaocloud.*` | 不需要可整段删掉，不影响去广告 |

## 效果边界（先说清）

番茄小说是公认**不能完全去广告**的 App：

- ✅ 能去掉：开屏广告、阅读插屏、激励视频等走穿山甲 SDK 下发的广告。
- ❌ 去不掉：信息流里、章末由番茄自家接口和正文一起下发的推广卡片。这类广告和小说内容在同一个响应里，域名层拦不掉，强行 MITM 改响应体又容易被风控或把阅读弄坏，本模块不做。

另外，广告位可能出现空白占位或短暂转圈，这是 SDK 拉不到广告的表现，属正常。

## 说明

- 规则只用 `DOMAIN` / `DOMAIN-SUFFIX` / `DOMAIN-KEYWORD` / `DOMAIN-REGEX` + `REJECT`，不碰 `snssdk.com`、`zijieapi.com`、`fqnovel.com`、`byteimg.com` 等混合业务主域，不影响阅读、听书、账号和支付。
- 如果某个版本更新后广告又回来了，多半是换了投放域名，欢迎提 issue 附上抓到的域名。
