# Book Graph

[在线试玩：这句话是作者的观点吗？](https://xfzz7.github.io/book-graph/) · [下载 Skill 安装包](https://github.com/xfzz7/book-graph/releases/download/0.2/nonfiction-book-graph-0.2.zip)

**把一本非虚构书拆成可追溯的论证图，生成一份离线 HTML 导读和一份 Markdown 笔记。**

“热爱可以战胜疲劳。”这句话确实出现在示例书里。把它摘进摘要，却恰好把作者的意思说反了。

```mermaid
flowchart LR
    A["为什么最投入的人<br/>反而常常最先垮掉？"] -->|反驳| B["对手观点<br/>真正热爱工作的人不会厌倦"]
    A -->|支持| C["作者主张<br/>厌倦是注意力透支的警报"]
    D["访谈记录<br/>47 人中有 39 人经历过这种状态"] -->|支持| C
```

摘自原创示例《注意力的收支》。[读原文](examples/mini/book.txt) · [看 Markdown 导读](examples/mini/work/guide/注意力的收支_导读.md) · [直接下载交互版 HTML](https://github.com/xfzz7/book-graph/releases/download/0.2/book-graph-0.2-demo.html) · [0.2 版本说明](https://github.com/xfzz7/book-graph/releases/tag/0.2)

下载 HTML 后，用浏览器打开即可。进入「逐章 → 第一章」，点标有「对手观点」的笔记，查看作者的反驳和原文定位短句。再翻到「审视」，看看哪条主张只靠一个人的经历支撑。

## 先跑示例

建议使用已在 CI 验证的 Python 3.11 或 3.14。示例已附笔记和核查记录，无需模型或 API Key。

```bash
git clone --depth 1 --branch 0.2 https://github.com/xfzz7/book-graph.git nonfiction-book-graph
cd nonfiction-book-graph
python3 scripts/bg.py check --final -w examples/mini/work
python3 scripts/bg.py build -w examples/mini/work -o work/guide
```

打开 `work/guide/注意力的收支_导读.html`。HTML 可以展开论证、查看跨章关系、搜索和自测；同目录的 Markdown 保留主干与支撑，适合放进笔记软件。

## 换成自己的书

Book Graph 是给 AI Agent 用的 [Skill](SKILL.md)。**Agent 负责阅读、转述和判断；Python 脚本负责分章、校验和导出。** 只运行 `prepare` 不会自动写出一份导读。

下载并解压 [精简安装包](https://github.com/xfzz7/book-graph/releases/download/0.2/nonfiction-book-graph-0.2.zip)，将整个 `nonfiction-book-graph` 文件夹放进 Agent 的技能目录，或直接让能读写文件、运行 Python 的 Agent 打开解压目录。安装包只含 Skill 运行文件；想跑上方的样书示例或参与开发，请克隆完整仓库。把下面的路径换成你自己的：

```text
请按 SKILL.md 的流程，逐章精读 /path/to/book.epub，生成中文导读。
工作目录用 work/my-book。先核对目录，区分作者主张、反方观点和适用条件。
核查时请对照原文；如有子代理，交给没参与写笔记的子代理复核。
通过 check --final 后，交付 HTML 和 Markdown，说明仍有哪些不确定之处。
```

支持 EPUB、TXT、Markdown、按章分开的文本目录和文字版 PDF。PDF 需要 `pdftotext` 或 `pypdf`；扫描件请先做 OCR。每本书用独立工作目录，原书放在目录外。分享时只取 `guide/`，`source/` 和核查包里有原文。

## “通过核查”能说明什么？

脚本能核对定位短句是否真的出现在指定段落，发现跳段拼接、连续抄录和断开的引用。它不能判断一句转述是否曲解了作者。所以还要对照原文复核核心论点、各支柱及其依据、反方观点，并抽查其余笔记。改动已核查的命题或依据后，旧结论会失效。

`python3 tests/test_bg.py` 可运行 46 项测试（没有 Node.js 时跳过关系图运行测试）。测试覆盖的是工具行为，不是每本书的解读质量。

[阅读方法](references/reading.md) · [数据格式](references/schema.md) · [核查规则](references/audit.md) · [测试与局限](REPORT.md)
