---
layout: post
title: "GPT 的新模型碉堡了！"
date: 2026-12-14
---

不到一个月前，我才写了篇《赶快去用 Gemini，我们都低估了谷歌》。

文章最后，我还狠狠吐槽了一顿 OpenAI 的 Codex：额度减半、不说人话、又重又卡，除了做图实在想不出它还能干嘛。

结果前两天，OpenAI 直接甩出了 GPT-6.3 Astra。

Sam Altman 自己在 X 上都发了一句：“GPT-6.3 Astra 来了，请原谅我们上一个模型吧。”

高强度试完一圈，我必须火速打脸改口：

<strong>确实可以把主力切回 GPT 了。</strong>

再见Claude 👋

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-01.jpg)

## 我的四个感受

第一，它终于“说人话”了。

人终究是跟人打交道。

一个模型技术再牛逼，天天端着一股翻译腔、不说人话，用起来照样很痛苦，对不对？

GPT-6.3 Astra 在这点上改善很大。当然，它肯定还是比不上 Gemini 那么灵动。

但我反而很能理解。

就像人的性格，一个人做工程越严谨，性格就不可能那么活泼。

我们总喜欢一个工具自带多重人格，可现实里很多东西本身就是矛盾的。越灵动，就越容易忽略 bug；越不容易忽略 bug，说话就没那么跳脱。

能在这两头之间找到平衡就很不错，我觉得 6.3 这次拿捏得挺好。

第二，做项目规划，GPT 现在在我心里排第一。

以前做项目规划我主要用 Claude，但现在发现它有个很严重的问题，就是太容易偷懒。

好像输出有预算一样，能一个字就不三个字。

哪怕用它最强的 Claude Fable，干着干着也容易敷衍省事。

这次我把自己的三个 SaaS 网站项目全丢给 GPT-6.3 Astra 去探讨怎么百倍增长。它考虑得非常周到，会主动去拉后台真实的使用数据，老老实实做科学分析，而不是拍脑袋瞎编。

Gemini 最大的问题是不严谨、过分自大，而且特别爱拍马屁。

不管你说什么目标，它张口就是“你太牛了、这想法绝了”。

GPT 则是规划极稳、执行一直在线。它唯一的问题是有时候有点“过分考虑”，坏处是略显啰嗦繁琐，好处是代码写得更安全规范。

而做真实项目，代码安全本来就是底线。

第三，补上了原生多模态，审美提上来了。

6.3 现在能原生看图、听声音、看视频。

这事为什么重要？

因为审美真的很重要。

多说一嘴，这也是很多普通人做网站、做工具的一大优势。

程序员往往容易陷入技术层面，做出来的东西功能没毛病，但审美往往差点。

可只要是给人用的东西，美感也是重要的生产力。

看游戏皮肤就是最好的证明，为什么大家愿意花那么多钱买皮肤、搞装扮？因为好看，人就更愿意用。

GPT 只要把审美提上来，再加上原本的工程底子，前端它现在也能做了。

第四，能看图看视频，整个工作流就能全放进去。

前端让它自己写、自己截图、自己看录屏检查交互。

这一点 Claude 一直做不好，Claude 看视频是一帧一帧切静态图去看，很多动态变化、过渡卡顿、交互反馈它根本看不见。

以前只能用 gemni 来补齐这一环。

把这四点整合起来会发现：GPT-6.3 Astra 几乎找不到什么缺点了。

我一直有个理念，就是工具其实是越少越好的。

因为工具越多，闭环的缺口就越大，效率就越慢。

哪怕只是一次简单的复制粘贴，对效率的影响其实都是巨大的，而不是 5%、10%。

所以这一点才是 GPT 最牛逼的地方：它把之前我们要在三个模型上面做的事情，现在全部整合在一个模型上面了。

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-02.jpg)

那我们自动化开发的效率可能就是 3 倍、5 倍、10 倍的提高。

而且 OpenAI 这次难得给了三倍额度，所以昨天晚上我一口气就烧完了 Pro 的一周额度。

下面，看下数据和其他人的评测。

enjoy～

## 01 数据分数反超，成本打到十分之一

GPT-6.3 Astra 支持 105 万上下文和 12.8 万最大输出，API 速度比上一代快了 25%，价格维持原样（输入 8 美元、输出 40 美元每百万 Token，缓存输入 0.4 美元）。

订阅端的 ChatGPT Plus、Pro、Business 套餐的额度直接翻了 3 倍。

还有个重点是这次 OpenAI 首次在官方跑分表里，明牌标出了“单任务预估成本”。

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-03.jpg)

智能体编程榜 Terminal-Bench 4.1：

GPT-6.3 Astra 拿下 67.3%，平均单任务成本 4.40 美元；

Claude Fable 5.2 是 65.8%，平均单任务成本高达 49.98 美元；

Gemini 4 Neon 是 61.2%，单任务成本 5.82 美元。

分数正面反超 Claude Fable 5.2，单任务开销却只有对面的不到十分之一。

再看第三方权威榜单 Artificial Analysis 的综合智能指数和性价比曲线：

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-04.jpg)

## 02 前端和 3D 审美

以前吐槽 GPT 写前端，十个有九个是敷衍的“蓝紫渐变塑料风”。

这次 6.3 的口碑在 X 上彻底反转，最先出圈的就是前端和 3D 效果。

先看 OpenAI 官方这条 7.5 万赞的发布视频，连这条发布会宣传片本身，都是 GPT-6.3 Astra 自己写代码做出来的。

<video src="https://xsssn.com/uploads/2026/gpt-6-3-astra-comeback/v1_openai_launch.mp4" controls playsinline preload="metadata" style="max-width:100%"></video>

▲ 视频来自 @OpenAI（7.5 万赞），GPT-6.3 Astra 端到端亲手制作了自己的发布会视频

开发者 Matt Shumer 上个月刚公开吐槽 GPT-6.2 “完全没法用”，拿到 6.3 测了一周直接改口，发了一条 1.1 万赞的实测视频。

他用一句话生成了一个实时物理破坏游戏，建筑受攻击后会按物理引擎实时崩塌。

<video src="https://xsssn.com/uploads/2026/gpt-6-3-astra-comeback/v2_mattshumer_destruction.mp4" controls playsinline preload="metadata" style="max-width:100%"></video>

▲ 视频来自 @mattshumer\_（1.1 万赞），一句话生成的实时物理破坏游戏

另一个在 X 上刷屏的测试来自 @higgsfield_ai。

他们用 GPT-6.3 Astra 搭配 Higgsfield 直接建了一整座 3D 城市，光影、材质和空间穿行感都很完整：

<video src="https://xsssn.com/uploads/2026/gpt-6-3-astra-comeback/v3_higgsfield_3d_0.mp4" controls playsinline preload="metadata" style="max-width:100%"></video>

▲ 视频来自 @higgsfield_ai，让 GPT-6.3 Astra 直接建一整座 3D 城市

再看 @AI_Screening 做的四模型同题同屏实测（上回写 Kimi 评测时也引用过他）。

同一道“日落公路骑行动画”的题，把 GPT-6.3 Astra、Claude Fable 5.2、Gemini 4 Neon 和 GPT-6.3 Astra 中等档放在同一个屏幕里直接对比：

<video src="https://xsssn.com/uploads/2026/gpt-6-3-astra-comeback/v4_aiscreening_4way.mp4" controls playsinline preload="metadata" style="max-width:100%"></video>

▲ 视频来自 @AI_Screening，GPT-6.3 Astra vs Claude Fable 5.2 vs Gemini 4 Neon 同题同屏对比

## 03 原生音视频理解

以前很多模型号称多模态，其实是偷偷把声音转文字、把视频切几张静态图再喂进去。

语气、节奏、微小的画面卡顿这些细节很难被发现。

GPT-6.3 Astra 这次是真正的原生音视频理解，直接把声音和视频流当成原生 Token 吃进去。

在 1 小时视频问答测试 LVBench 上，准确率提到了 90.6%，但单次回答成本从上一代的 5.11 美元降到了 0.26 美元，省了 95%。

直接看 OpenAI 开发者账号发的原生音视频实战演示：在钢琴和大提琴现场合奏的画面里，它直接听懂人声和不同乐器的音轨节奏，并和画面里的演奏动作精准对齐：

<video src="https://xsssn.com/uploads/2026/gpt-6-3-astra-comeback/v5_openaidevs_audiovideo.mp4" controls playsinline preload="metadata" style="max-width:100%"></video>

▲ 视频来自 @OpenAIDevs（1692 赞），GPT-6.3 Astra 原生听懂钢琴与大提琴合奏并同步理解画面

落到咱们日常开发上，这个能力的价值太大了。

以前前端写完动画、交互、音效，Claude 只能一帧一帧截图看，根本看不到动态变化。

现在 6.3 可以自己渲染、自己看录屏、自己查交互卡顿和动效错位，把写前端、看动态自检和自动修复一口气跑通。

## 04 后端与 24 小时持久模式

后端和复杂工程这块，6.3 还有一个新能力，叫 24 小时持久模式（Persistent Mode）。

在 Codex 和 API 里，你可以把一个特别复杂的硬骨头丢给它，让它连续自主跑上几个小时甚至一整天，自己写测试脚本、跑验证、查边界、修 bug，不用你在旁边一句句催。

看官方公布的 KernelGen 1P v4 实测数据：从 6.2 的约 39%，涨到 6.3 Max 的约 61%，开启 24 小时持久模式后直接飙到近 77%。

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-05.png)

▲ 图来自 @OpenAI（1765 赞），开启 24 小时持久模式后，复杂工程任务得分大幅跃升

## 05 写作实测

下面看一下 gpt 的写作能力。

Every 的 CEO Dan Shipper 测完 6.3 感叹了一句：“用 ChatGPT 写作重新变得令人愉快了。”

他还做了两张对比图。

第一张统计了六个模型用词的具象程度：

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-06.jpg)

▲ 图来自 @danshipper，GPT-6.3 Astra 的名词里有 53% 是真实世界摸得着的东西，Claude 和 Gemini 只有 5% 到 11%

第二张是六个模型的写作句长可视化对比，同一道题：Astra 6.3 干脆利落只写了 12 句、157 词；Claude Fable 写了 433 词；Gemini 4 Neon 直接狂飙了 54 句、1081 词。

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-07.jpg)

▲ 图来自 @danshipper（385 赞），同一道写作题，Astra 6.3 极其克制精炼，Gemini 4 Neon 则极度发散话痨

看完海外评测，我也把本机 Codex CLI 升级到最新版 0.177.3，切到 gpt-6.3-astra，裸测了两道考“活人味”的中文题——其实是让 Gemini 出题，然后调用 Codex 来回答并记录的。

第一题，让它扮演小团队老板，在微信群里吐槽同事交的“蓝紫塑料风且提交按钮点不动”的 AI 网页；

第二题，让它写一段 200 字的公众号观点短评，题目是“为什么写代码越严谨的 AI，聊天往往越不灵动”。

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-08.png)

有点出乎意料。

以前 GPT 写中文那种“综上所述、值得注意的是”的僵硬翻译腔，这次基本消失了，甚至能写出“蓝紫渐变跟不要钱似的”这种大白话。

但细品骨子里还是个克制、讲逻辑的聪明工程师。

写观点短评、改产品文案、日常沟通没问题；可真要写那种特别灵动的长文章，还是 Gemini 更顺手。

## 06 一个惊喜

昨晚到今天，我又用 Codex 里的 GPT-6.3 Astra 高强度跑了一轮真实项目，有个非常大的惊喜。

就是输入框里的“下一步预测”功能。

简单讲就是AI 做完了你布置的事之后，会直接在你的输入框里面给你下一步的建议。

在 OpenAI Codex 里叫 Composer predictions（输入预测），在 Claude Code 里叫 Prompt Suggestions（灰字提示建议）。

两家都有，但用下来体验天差地别。

Claude Code 的 Prompt Suggestions 有个很烦人的毛病：经常为了建议而建议。

明明十件事可以合在一起说完，它非要拆成一件一件挤牙膏。

你点完一件，它再给你弹下一件；

弄完了，它再弹一件。

没完没了，就跟裹脚布一样。

高强度用下来，我每天感觉自己跟个机器鼠标一样，只能一直点点点，如果你高强度使用 Claude，你应该知道我在说什么。

Reddit 上面也是一大堆开发者都在吐槽这功能太碎、还白烧额度，专门发帖教怎么进配置把它关掉。

而 GPT-6.3 Astra 的 Composer predictions 明显更宏观，一次能把一串事说完整。

看昨晚的真实截图：

![](https://xisheng687.github.io/xisheng-notes/assets/posts/2026-12-14-gpt-6-3-astra-comeback/body-09.png)

我在做一个 AI 客服的软件，然后在评测模型和提示词。

刚测完盲评未过线，它直接在输入框里用灰字帮我预测出了一整段推进指令，包括开多个独立任务窗口联合排查、把风险识别和对话状态与回复生成解耦、用真实脱敏历史跑多语言测试、再用全新未见题独立盲评，双双达标 55% 直接部署上线。

而且还学会了我不耐烦的语气……

按一下 Tab 直接开始，省脑子啊～

## 07 我的账号规划

盘完这一圈，结论已经很清楚了。

GPT-6.3 Astra 把以前最大的几个槽点，额度少、不说人话、前端审美差、没原生音视频，一口气全补齐了，还顺手把单任务成本打了下来。

所以我在 24 小时内烧干了两次周额度之后，把 Codex 从一百美金升级到了两百美金。

不过因为太好用了，估计一个 GPT 不够，得再充两个了。

然后两个 Claude 账号先降到最低套餐，Gemini 降到 100 美元档。

Grok 我已经退订不用了。

我现在的模型使用习惯：

项目规划、前后端开发、数据分析、多模态干活全部切回 GPT-6.3 Astra；

长文写作、用户体验分析，交给 Gemini；

Claude 我现在反而真的找不到非它不可的需求了，因为以前给 Claude 干的活，现在都能交给 GPT 了。
