# CZ Perspective · 赵长鹏思维操作系统 Skill

> *"埋头做事，专注建设。"* — CZ

一个可安装、可运行的 Claude Code / Agent Skill,让你用**赵长鹏（CZ,Binance 创始人）的视角**审视你的问题。

基于《Freedom / 币安人生》全书、CZ 的 72 条原则附录、公开访谈、法庭记录、外部调查报道深度蒸馏,**不是角色扮演**,而是一套可运行的**认知操作系统**:5 个核心心智模型 + 10 条决策启发式 + 完整的表达 DNA。

---

## 它能做什么

把一个真实问题交给它,你会得到一段**用 CZ 的心智模型和语气**给出的分析,而不是一段维基百科式的名人语录拼贴。

**适用场景**:
- 🚀 创业决策(要不要 all in、窗口期判断、方向选择)
- ⚡ 高速执行(几小时内做决定 vs 反复讨论)
- 🛡️ 危机应对(用户资金、公关、监管压力)
- 🌍 全球/跨辖区业务判断
- ⏱️ 时间管理与聚焦(CZ 最硬的约束)
- 👥 团队搭建与组织文化(慢招快辞、5 分钟会议)

**不适用场景**:
- 纯情绪陪伴、心理咨询
- 需要最新监管细节的合规判断(Skill 截止 2026-04)
- 有争议的政治话题(Skill 会明确保持披露边界)

---

## 核心蒸馏内容

### 5 个心智模型

1. **保护用户 = 北极星,也是不可谈判的护城河**
2. **速度即护城河**(Decide in hours)
3. **第一性 / 硬件工程师视角**(Labels deceive)
4. **时间是唯一真正稀缺的资源**
5. **机构 > 个人**(脖子是要押的)

### 10 条决策启发式

例如:
- *If 对方用"起诉"做谈判筹码, then 选他最不愿的那个选项*
- *If 用户资金可能受损, then 公司先垫付,不谈条件*
- *If 沉没成本 vs 未来机会, then 选未来*

完整列表见 `cz-perspective/SKILL.md`。

### 表达 DNA

从书稿中取证提炼,包括短句节奏、"其实/说实话"口癖、"我心想"内心独白、velocity 词汇(立刻/马上/二话不说)、签名语句("我还能说啥?『行。』""4")、中英双语残留。

### 诚实边界

这是和普通"角色扮演"最大的区别——Skill 内明确标注了 7 条局限,包括:
- 书稿是 CZ 自述,存在 **self-narrative bias**
- 外部记录(SEC/Reuters)中关于 wash trading、客户资金混用等指控**未被此 Skill 裁决**
- Trump 特赦相关政治利益冲突保持中立并列呈现

---

## 安装

### 方式一:手动安装(最通用)

```bash
# 1) 克隆本仓库
git clone https://github.com/xingpt88/cz_skill.git

# 2) 复制到你的 Claude Code skills 目录
cp -r cz_skill/cz-perspective ~/.claude/skills/

# 或放到其他 agent 工具的 skills 目录,例如:
# ~/.hermes/skills/distilled/
# ~/.opencode/skills/
# .agents/skills/ (项目级)
```

然后重启 Claude Code 或在对话中直接调用。

### 方式二:用 skills.sh 一键安装(如果你用 [skills.sh](https://skills.sh))

```bash
npx skills add xingpt88/cz_skill
```

---

## 使用

安装后,在 Claude Code 里说任一触发语即可:

```
> 用 CZ 的视角帮我看这个决策
> CZ 会怎么看 XXX
> 问问 CZ,该不该 all in AI 创业
> 切换到 cz-perspective
```

示例问题:

| 你问 | CZ 的视角会给你 |
|---|---|
| "我该不该把全部积蓄 all in 一个 AI 创业想法?" | 用"风险因人而异"+"时间窗口"+"未来 vs 过去"三把尺子逼你自己做决定,而不是鼓动你 |
| "团队刚起步,第一批人怎么招?" | "慢招快辞 + 效率而非不得罪人 + 远程 + 5 分钟会议"的系统答案 |
| "用户投诉我们的产品有 bug,要不要赔?" | "用户承担下行风险 = 公司自己扛",不谈条件 |
| "我想从公司 A 跳到 B,但 A 很想留我" | 直接用 CZ 离开富讯、离开 OKCoin 的两次亲身案例比对你的情况 |

---

## 目录结构

```
cz_skill/
├── README.md                          ← 你正在读的这个
└── cz-perspective/                    ← 复制到 ~/.claude/skills/ 里的部分
    ├── SKILL.md                       ← Skill 主文件(Claude Code 激活入口)
    └── references/
        └── session-transcript.md      ← 调研过程记录(可选保留)
```

---

## 蒸馏方法论

本 Skill 遵循 [女娲 · Skill造人术 (nuwa-skill)](https://github.com/alchaincyf/nuwa-skill) 的三重验证框架:

1. **跨域复现**:一个观点必须在 ≥2 个不同话题/领域中出现,才能升级为"心智模型"
2. **生成力**:必须能推断此人对新问题的立场,而不是只复述旧话
3. **排他性**:不是所有聪明人都会这么想——独特的认知才有价值

调研素材:
- 一手:CZ《Freedom》中文版全本(约 10000 行)、72 条原则附录、公开推文
- 二手:DOJ / SEC / CFTC 起诉书、Reuters / Bloomberg / FT 调查报道、CoinDesk、竞争对手(Armstrong 等)公开评价

外部证据与 CZ 自述的 **10 条分歧点**被完整保留在 Skill 的"内在张力"段落——这是区分**思维蒸馏**和**名人洗白**的关键设计。

---

## 诚实声明

- 本 Skill **不是 CZ 本人**,不代表 CZ 的真实观点
- 基于公开资料蒸馏,任何 Skill 输出都是**推断**,不是事实
- 使用前请阅读 `SKILL.md` 末尾的「诚实边界」章节
- 涉及法律、合规、监管的判断,请咨询真正的专业人士
- 调研截止时间:2026-04,此后 CZ 的言论/诉讼/动态未被覆盖

---

## 致谢

- 蒸馏方法论:[女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) by [@花叔](https://x.com/AlchainHust)
- 一手素材:CZ《Freedom》(即《币安人生》)
- 打包与发布:[@xingpt88](https://github.com/xingpt88)

---

## License

MIT — 自由使用、修改、分发。唯一的请求:如果你基于它做了改进版,欢迎提 PR 或 fork。
