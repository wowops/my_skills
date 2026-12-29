# Skills · 学习与科研提示词

这里收录了 15 份 Markdown 提示词和学习笔记，涵盖讲义批注、模拟卷设计、学者调研、论文写作和科研答辩。

打开对应文档，把提示词复制给 AI 助手，或直接让助手读取文件。先替换文中的 `【占位符】`，再提供自己的材料和输出目录。课程编号对应具体的出题示例，换课时请一并调整考试范围、题型、时长和分值。

## 读讲义

| 选择 | 适合的读法 |
| --- | --- |
| [交互式 HTML 讲义](course/lecture/html_teach.md) | 希望边读边看讲解。先生成带批注的离线讲义，悬停编号预览范围，点击查看解释和公式推导。 |
| [自读版 HTML 讲义](course/lecture/html_teach_reading_first.md) | 希望自己先想一遍。先划分阅读步骤，遇到问题再按提问添加批注。 |
| [PDF 讲义批注](course/lecture/pdf_teach.md) | 希望保留 PDF。按原文顺序对照中文复述和英文术语，保留生成源文件，方便后续修改。 |

例如，选用自读版时，可以这样开始。

> 请读取 `course/lecture/html_teach_reading_first.md` 和我上传的讲义。先给我安排第一轮阅读步骤，等我提问后，再把解释补到对应位置。

## 准备期末考试

以下是生成模拟卷的提示词。使用前请按照课程规定准备获准使用的资料，并以本学期的考试通知为准。

| 课程示例 | 组卷思路 |
| --- | --- |
| [COMP3511 · 操作系统](course/exam/COMP3511_final_mock_exam.md) | 按历年题组 3 套 150 分钟试卷，检查知识点覆盖情况，再为缺口补题。 |
| [COMP4212 · 强化学习](course/exam/COMP4212_final_mock_exam.md) | 设计 4 套 120 分钟试卷，另设专题练习，兼顾证明与伪代码。 |
| [COMP4421 · 图像处理](course/exam/COMP4421_final_mock_exam.md) | 参考期中题型和难度，按期末范围设计 3 套试卷，按需补题。 |
| [ECON1220 · 经济学思维](course/exam/ECON1220_final_mock_exam.md) | 设计 2 套 120 分钟简答题试卷。 |
| [EMIA4110 · 实用机器学习](course/exam/EMIA4110_final_mock_exam.md) | 设计 3 套 180 分钟试卷和专题练习，包含 PyTorch 与 NumPy 编程题骨架。 |

## 调研学者与联系导师

1. [收集并核验论文](find_prof/paper.md)　提供学者姓名、年份、Google Scholar 主页和保存目录。由 Antigravity 使用 [agent-browser](https://github.com/vercel-labs/agent-browser) 等工具收集、去重并检查 PDF，在 `papers.md` 中记录缺失项，供 Codex Skydive 后续处理。只使用已授权的浏览器会话和有权访问的资料。
2. [分析研究方向](find_prof/analyze.md)　结合论文标题、关键词、摘要、机构和年份，梳理主题变化、研究方法、数据和合作关系。
3. [准备本科生入组邮件](find_prof/undergraduate_lab_email.md)　从课题组资料中找出具体切入点，再组织个人经历、附件与面谈请求。
4. [拟定研究计划](find_prof/advisor_research_plan.md)　结合导师的研究方向和自己的基础，安排未来两到三年的研究任务。

## 写作、答辩与项目交接

- [课程论文写作](course/report/ai_course_paper.md)　从文献检索和观点分歧入手，练习把选题收窄成可论证的提纲。
- [科研与竞赛答辩](presentation/defense/defense_tips.md)　组织论证、设计幻灯片、准备问答，最后用检查表逐项核对。
- [项目交接](projects/write_handoff.md)　让助手把一次满意的协作整理成 `handoff.md`，记录流程、判断标准和可分享的参考案例，方便下次接续。

## 材料与来源

仓库只提供文字文档。生成讲义、核验 PDF 等步骤需要助手具备对应的文件处理能力。课程原件、论文全文、个人研究材料和账号信息均未随附。

课程论文、入组邮件、研究计划和答辩四篇笔记根据 B 站 UP 主 **依问三不知** 的视频整理，原视频链接见各篇正文。
