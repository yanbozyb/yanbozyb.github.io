---
title: Yanbo Zhou | UC San Diego
description: Yanbo Zhou is a Ph.D. candidate in Computer Science at UC San Diego working on memory and storage systems for cloud infrastructure.
---
` `
<!-- * is used for splitting context -->
{{< example src="my3.jpg" alt="xxx" >}}
Ph.D. Candidate  
[Non-Volatile Systems Lab (NVSL)](https://www.nvsl.io/)  
[University of California, San Diego](https://ucsd.edu/)  

[Email](mailto:yaz093@ucsd.edu) / [Linkedin](https://www.linkedin.com/in/yanbo-zhou-b37632291/) / [Google Scholar](https://scholar.google.com/citations?hl=en&user=T5KZshEAAAAJ)   

*
- Cloud and AI Infrastructure
- Memory and Storage Systems
- Efficient I/O Processing
- Software/Hardware Co-design
{{< /example >}}

I am a fourth-year Ph.D. student in Computer Science at [UC San Diego](https://ucsd.edu/), advised by Prof. [Steven Swanson](https://swanson.ucsd.edu/).
My research focuses on building system software across memory, storage, and I/O for cloud and agentic AI infrastructure.
My work includes software-defined memory ([OSDI'26](https://www.usenix.org/conference/osdi26/presentation/zhou-yanbo)), reliable and cost-effective storage systems ([USENIX ATC'20](https://www.usenix.org/system/files/atc20-xue_0.pdf), [EuroSys'24](https://yanbozyb.github.io/paper/csal_eurosys.pdf)), and efficient I/O processing ([SOSP'25](https://yanbozyb.github.io/paper/sandman_sosp.pdf), [FAST'26](https://www.usenix.org/conference/fast26/presentation/yang)). More recently, I have been exploring agent-native memory and storage systems to scale execution and serving of AI agents ([arXiv'26a](https://arxiv.org/abs/2612.14394), [arXiv'26b](https://arxiv.org/abs/2610.41508), [arXiv'26c](https://arxiv.org/abs/2607.00151)).

Before my Ph.D., I was a software engineer at **Alibaba Cloud** (2019 - 2023) where I built Alibaba Cloud’s [local storage product portfolio](https://www.alibabacloud.com/help/en/ecs/user-guide/local-disks) from the ground up as a founding member of the team. At Alibaba, I led the [Cloud Storage Acceleration Layer (CSAL)](../paper/csal_eurosys.pdf) project, which enabled the adoption of high-density QLC SSDs in place of HDDs in cloud storage systems.
Another significant project I led was an [ASIC/SoC co-designed DPU](https://www.usenix.org/conference/fast26/presentation/yang) for cloud storage, which received the **Best Paper Award** at USENIX FAST'26.

<p class="job-market-notice">I am on the job market, looking for faculty roles in systems! Check out my <a href="../cv.pdf">CV</a> and <a href="../jobmarket/statement.pdf">Research Statement</a>.</p>

{{< colorHeadLight color=black >}}Selected Publications{{< /colorHeadLight >}}
{{< pub venue="OSDI'26" >}}
**Break on Through to the Other Side: Pooling Memory Elastically with RamRyder**  
**<span class="name">Yanbo Zhou</span>**, <span class="name">Erci Xu</span>, <span class="name">Dongjoo Seo</span>, <span class="name">Adam Manzanares</span>, <span class="name">Steven Swanson</span>  
20th USENIX Symposium on Operating Systems Design and Implementation (OSDI), 2026.  
[[Paper]](https://www.usenix.org/system/files/osdi26-zhou-yanbo.pdf) / [[Slides]](../slides/osdi26_slides_11_zhou-yanbo.pdf) / [[Talk]](https://www.usenix.org/conference/osdi26/presentation/zhou-yanbo) / [[Project Page]](https://ramryder-project.github.io/)
{{< /pub >}}

{{< pub venue="FAST'26" >}}
**Here, There and Everywhere: The Past, the Present and the Future of Local Storage in Cloud**  
<span class="name">Leping Yang</span>, **<span class="name">Yanbo Zhou</span>**, <span class="name">Gong Zeng</span>, <span class="name">Li Zhang</span>, <span class="name">Saisai Zhang</span>, <span class="name">Ruilin Wu</span>, <span class="name">Chaoyang Sun</span>, <span class="name">Shiyi Luo</span>, <span class="name">Wenrui Li</span>, <span class="name">Keqiang Niu</span>, <span class="name">Xiaolu Zhang</span>, <span class="name">Junping Wu</span>, <span class="name">Jiaji Zhu</span>, <span class="name">Jiesheng Wu</span>, <span class="name">Mariusz Barczak</span>, <span class="name">Wayne Gao</span>, <span class="name">Ruiming Lu</span>, <span class="name">Erci Xu</span>, <span class="name">Guangtao Xue</span>  
24th USENIX Conference on File and Storage Technologies (FAST), 2026.  
<span class="pub-award">Best Paper Award</span>  
<span class="pub-note">Ristretto (our ASIC/SoC co-designed DPU architecture) has been deployed at scale in cloud data centers.</span>  
[[Paper]](https://www.usenix.org/system/files/fast26-yang.pdf) / [[Slides]](../slides/FAST26_presentation.pdf) / [[Talk]](https://www.usenix.org/conference/fast26/presentation/yang)
{{< /pub >}}

{{< pub venue="SOSP'25" >}}
**Sleeping with One Eye Open: Fast, Sustainable Storage with Sandman**  
**<span class="name">Yanbo Zhou</span>**, <span class="name">Erci Xu</span>, <span class="name">Anisa Su</span>, <span class="name">Jim Harris</span>, <span class="name">Adam Manzanares</span>, <span class="name">Steven Swanson</span>  
31st ACM Symposium on Operating Systems Principles (SOSP), 2025.  
[[Paper]](../paper/sandman_sosp.pdf) / [[Slides]](../slides/sandman_updated.pdf)
{{< /pub >}}

{{< pub venue="EuroSys'24" >}}
**CSAL: the Next-Gen Local Disks for the Cloud**  
**<span class="name">Yanbo Zhou</span>**, <span class="name">Erci Xu</span>, <span class="name">Li Zhang</span>, <span class="name">Kapil Karkra</span>, <span class="name">Mariusz Barczak</span>, <span class="name">Wayne Gao</span>, <span class="name">Wojciech Malikowski</span>, <span class="name">Mateusz Kozlowski</span>, <span class="name">Lukasz Lasek</span>, <span class="name">Ruiming Lu</span>, <span class="name">Feng Yang</span>, <span class="name">Lilong Huang</span>, <span class="name">Xiaolu Zhang</span>, <span class="name">Keqiang Niu</span>, <span class="name">Jiaji Zhu</span>, <span class="name">Jiesheng Wu</span>  
19th ACM European Conference on Computer Systems (EuroSys), 2024.  
<span class="pub-note">CSAL has been upstreamed into SPDK</span> (see our [source code](https://github.com/spdk/spdk/tree/master/lib/ftl))  
<span class="pub-note">CSAL has been deployed at scale in cloud data centers</span> (see our [white paper](../paper/csal_white_paper.pdf) and [story](https://news.solidigm.com/en-WW/231383-csal-qlc-game-changer-and-open-source-solution-for-the-future/))    
[[Paper]](../paper/csal_eurosys.pdf) / [[Slides]](../slides/csal_eurosys_used_for_external.pdf) / [[Press]](https://www.theregister.com/2024/05/02/alibaba_cloud_csal_ecs_scaling/) / [[Project Page]](https://www.solidigm.com/products/software/csal.html)  
[Talks from my collaborators: [Tech Field Day'22](https://www.youtube.com/watch?v=uLFYkoJaYpM), [Tech Field Day'23](https://www.youtube.com/watch?v=tAdQC5G0S8o), [SNIA SDC'22](https://www.youtube.com/watch?v=qeNBSjGq0dA), [SNIA SDC'23](https://www.theregister.com/2024/05/02/alibaba_cloud_csal_ecs_scaling/)]
{{< /pub >}}

{{< pub venue="ATC'20" >}}
**Spool: Reliable Virtualized NVMe Storage Pool in Public Cloud Infrastructure**  
<span class="name">Shuai Xue</span>, <span class="name">Shang Zhao</span>, <span class="name">Quan Chen</span>, <span class="name">Gang Deng</span>, <span class="name">Zheng Liu</span>, <span class="name">Jie Zhang</span>, <span class="name">Zhuo Song</span>, <span class="name">Tao Ma</span>, <span class="name">Yong Yang</span>, **<span class="name">Yanbo Zhou</span>**, <span class="name">Keqiang Niu</span>, <span class="name">Sijie Sun</span>, <span class="name">Minyi Guo</span>  
2020 USENIX Annual Technical Conference (ATC), 2020.  
[[Paper]](https://www.usenix.org/system/files/atc20-xue_0.pdf) / [[Slides]](https://www.usenix.org/system/files/atc20-paper398-slides-xue.pdf)  
{{< /pub >}}

{{< pub venue="arXiv'26a" >}}
**Life in the Fast Lane: Scaling Agent Sandboxes with Cross-Node Fan-Out**  
**<span class="name">Yanbo Zhou</span>**, <span class="name">Jinyoung Moon</span>, <span class="name">Anisa Su</span>, <span class="name">Kyumin Park</span>, <span class="name">Dongjoo Seo</span>, <span class="name">Zaifeng Pan</span>, <span class="name">Yufei Ding</span>, <span class="name">Steven Swanson</span>  
arXiv preprint arXiv:2612.14394, 2026.  
Under submission  
[[Paper]](https://arxiv.org/abs/2612.14394)
{{< /pub >}}

{{< pub venue="arXiv'26b" >}}
**HiState: Hierarchical Prefix Cache Management for Hybrid LLM Serving in Agentic Workloads**  
<span class="name">Zaifeng Pan*</span>, <span class="name">Lucas Wang*</span>, <span class="name">Xinwei Qiang</span>, **<span class="name">Yanbo Zhou</span>**, <span class="name">Chang Chen</span>, <span class="name">Zhengding Hu</span>, <span class="name">Yue Guan</span>, <span class="name">Yufei Ding</span>  
arXiv preprint arXiv:2610.41508, 2026.  
Under submission  
[[Paper]](https://arxiv.org/abs/2610.41508)
{{< /pub >}}

{{< pub venue="arXiv'26c" >}}
**SmoothAgent: Efficient Long-Horizon LLM-Based Agent Serving with Lookahead Context Engineering**  
<span class="name">Zaifeng Pan</span>, <span class="name">Qianxu Wang</span>, <span class="name">Zhengding Hu</span>, <span class="name">Chang Chen</span>, <span class="name">Yue Guan</span>, **<span class="name">Yanbo Zhou</span>**, <span class="name">Steven Swanson</span>, <span class="name">Yufei Ding</span>  
arXiv preprint arXiv:2607.00151, 2026.  
Under submission  
[[Paper]](https://arxiv.org/abs/2607.00151)
{{< /pub >}}

[Full publication list](../publications/)
