<div align="center">

# Hi, I'm Tinara 

**ML Engineer · AI for Finance**

<p>
  <a href="https://www.linkedin.com/in/tinara-witharana"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:tnapthali@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a></p>

</div>

### 🧠 About me

Machine Learning graduate from Queen Mary University of London, interested in how AI can make finance smarter, especially agents that understand documents and data. I love building things end to end, taking an idea and turning it into something that works.

---

### 🚀 Featured projects

<p align="center">
  <a href="https://github.com/tinarawitharana/FinDocAgent">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=tinarawitharana&repo=FinDocAgent&theme=tokyonight&hide_border=true&border_radius=10&v=2" alt="FinDocAgent" />
  </a>
  <a href="https://github.com/elamurg/settlement-exception-manager">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=elamurg&repo=settlement-exception-manager&theme=tokyonight&hide_border=true&border_radius=10" alt="Settlement Exception Manager" />
  </a>
</p>

<details open>
<summary><b>📄 FinDocAgent</b> · multimodal AI agent for financial documents</summary>
<br>

An AI agent that reads financial documents the way an analyst would. Tested on the **Goldman Sachs** and **JPMorgan Chase** 2023 annual reports.

**🏦 Ask it about a full annual report**
```diff
  📘 JPMorgan Chase · 2023 Annual Report
  Q: What was JPMorgan Chase's total net revenue for 2023?
+ A: $158,104 million  ✅ found the right page and answered correctly
```

**🔍 Give it a bank statement**
```diff
  📄 Bank statement
+ ✅ Extracts totals and every line item
- ⚠️ Flags totals that don't reconcile with the line items
- ⚠️ Flags transactions with dates out of order
```

`LangGraph` `Qwen2-VL` `ChromaDB` `BM25` `RAG` `Python`

[View repo →](https://github.com/tinarawitharana/FinDocAgent)

</details>

<details>
<summary><b>🏦 Settlement Exception Manager</b> · trade reconciliation and break classification</summary>
<br>

Reconciles an internal trade book against custodian statements through the day, raises typed breaks for anything outside tolerance and classifies each break's root cause. Evaluated on a golden set of 5,000 generated trades plus hand-written edge cases.

`Python` `Agents` `Evaluation pipelines`

</details>

<details>
<summary><b>🧬 Few-Shot 3D Brain MRI Segmentation</b> · Attention U-Net on MRBrainS13</summary>
<br>

Segments brain tissue from 3D MRI with very little labelled data, using an Attention U-Net with multimodal input, residual blocks and deep supervision.

`PyTorch` `Medical imaging` `3D U-Net`

[View repo →](https://github.com/tinarawitharana/few-shot-brain-mri-segmentation)

</details>

<details>
<summary><b>🎬 Temporal Action Localization</b> · ActionFormer on THUMOS14</summary>
<br>

End-to-end ActionFormer implementation that finds when actions start and end in long untrimmed videos.

`PyTorch` `Video understanding` `Transformers`

[View repo →](https://github.com/tinarawitharana/thumos14-actionformer-tal)

</details>

---

### 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,flask,git,aws,gcp&theme=dark" alt="Skills" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/RAG-58A6FF?style=flat-square" />
  <img src="https://img.shields.io/badge/Vision--Language%20Models-8957E5?style=flat-square" />
  <img src="https://img.shields.io/badge/Computer%20Vision-2EA043?style=flat-square" />
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" />
</p>

---

### 🐍 Contribution snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tinarawitharana/tinarawitharana/output/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/tinarawitharana/tinarawitharana/output/github-contribution-grid-snake.svg" alt="Contribution snake" />
  </picture>
</p>
