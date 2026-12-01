![말투.zip — 韩语网感转换器](./screenshots/hero.png)

# 말투.zip

> 中文想好了，韩语网感交给我。

一个把中文改写成地道韩语网络语气的小工具。不是逐字翻译，是「韩国人真会怎么打字」。

## 在线体验

**https://maltu-zip.app.workbuddy.host/?sharecode=5WFTFPV7RH**

> 链接末尾的 `sharecode` 是访问凭证，复制时请完整保留。  
> 打开后需要自己接入一个模型 API Key；不会用到你在这里看到的任何密钥。

![首页预览](./screenshots/01-home.png)

## 它能做什么

- **一次拿到 24 条候选**：2 种场景（日常网聊 / SNS 社交媒体）× 4 种语气（朋友聊天 / 可爱撒娇 / 淡淡吐槽 / 礼貌自然）× 每格 3 条表达。
- **筛选不重复扣费**：生成后切换场景和语气，只是在本次结果里翻看。
- **黑话百科**：400+ 条韩语网络热词，可按韩文词、中文别名、初声检索；点词可填入输入框或作为本次生成提示。
- **自带协议、不自带 Key**：填自己的 Key 就能用，服务端不保存密钥。
- **多协议兼容**：OpenAI Chat Completions / Responses、Google Gemini、Anthropic Messages。
- **一键接入**：主流供应商预设好，粘贴 Key 即可开始。

![生成结果示例：筛选一组，三种表达同时展示](./screenshots/02-results.png)

## 为什么做这个

机翻能把意思翻对，但翻不出「느좋」「ㅇㅈㄹ」「현타」那种活人味儿。

这个工具的底线是：**忠实原意 > 语气自然 > 网感词汇**。热梗只能点睛，不能为了用梗改掉原句的事实、对象或情绪方向。生成后你可以在 24 条里挑最像自己的那一条。

## 接入方式一览

| 想用的服务 | 对应协议 | 备注 |
|---|---|---|
| Google AI Studio | Google Gemini API | 地址为 `https://generativelanguage.googleapis.com/v1beta` |
| GCP Vertex / 赠金 Key | Google Gemini API | 必须写项目级 `global` 路径，不能填裸地址或其他 location |
| OpenAI | OpenAI Chat Completions / Responses | 原生接口 |
| Anthropic / Claude | Anthropic Messages API | 原生接口 |
| DeepSeek、硅基流动及兼容中转站 | OpenAI Chat Completions | 填服务商给的 Base URL |
| 自建代理 / 公益反代 | 按服务商支持的协议 | 出站统一带浏览器 UA，避免被误拦 |

详细步骤、错误处理和隐私说明见 [使用说明书.md](./使用说明书.md)。

## 隐私与安全

- API Key 只保存在你自己的浏览器本地；请求带上去、用完即弃，服务端不存储、不写入日志。
- 生成历史也只在本机浏览器里，可以一键清空。
- 建议使用**余额较小的专用 Key**，不要填主力账号 Key。
- 带 `sharecode` 的链接是公开访问入口，不是 API Key；分享链接不会泄露你的 Key。

## 关于这个仓库

本仓库**只包含介绍与使用说明书**，不公开源码、词库数据或提示词细节。  
想看它长什么样，直接点上面的在线体验。

---

Made for people who want their Korean to sound like a person, not a textbook. 🌊
