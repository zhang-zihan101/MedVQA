# 1.Content

[TOC]



# 2.Paper List

## 2.1.Datasets & Benchmarks

### 2.1.1.General medical VQA datasets

| Dataset Name | Image | Q&A Pairs | Year |        Publication         |                         Link                          |
| :----------: | :---: | :-------: | :--: | :------------------------: | :---------------------------------------------------: |
|   VQA-RAD    |  315  |   3515    | 2018 |    Scientific Data 2018    |     https://www.nature.com/articles/sdata2018251      |
| VQA-Med-2019 | 4200  |   15292   | 2019 | Working Notes of CLEF 2019 |      https://ceur-ws.org/Vol-2380/paper_272.pdf       |
|   PathVQA    | 4998  |   32795   | 2021 |      ACL-IJCNLP 2021       |      https://aclanthology.org/2021.acl-short.90/      |
|    SLAKE     |  642  |   14028   | 2021 |         IEEE 2021          | https://ieeexplore.ieee.org/abstract/document/9434010 |

### 2.1.2.Robustness evaluation datasets

| Dataset Name | Base Dataset |          Robustness Type           | Year | Publication |                             Link                             |
| :----------: | :----------: | :--------------------------------: | :--: | :---------: | :----------------------------------------------------------: |
|   SLAKE-CP   |    SLAKE     | Counterfactual /Prior distribution | 2023 |   MICCAI    | https://link.springer.com/chapter/10.1007/978-3-031-43895-0_36 |
|  VQA-RAD-CP  |   VQA-RAD    | Counterfactual /Prior distribution | 2024 |     ACM     |      https://dl.acm.org/doi/abs/10.1145/3689096.3689459      |

## 2.2. Medical Visual Question Answering

### 2.2.1. Multimodal model

#### 2.2.1. 1YEAR 2025

| Year |      Model       | Publication |   VQA-RAD   |    SLAKE    | PATH-VQA |                             Link                             |
| :--: | :--------------: | :---------: | :---------: | :---------: | :------: | :----------------------------------------------------------: |
| 2025 | Gemini-2.5 Flash |    ICCV     | 72.37%(avg) | 63.74%(avg) |    --    | https://openaccess.thecvf.com/content/ICCV2025W/CVAMD/papers/Xiao_A_Dynamic_Agent_Framework_for_Large_Language_Model_Reasoning_for_ICCVW_2025_paper.pdf |



#### 2.2.1.2 YEAR 2024

| Year |   Model    | Publication |    VQA-RAD    | SLAKE | PATH-VQA |                        Link                        |
| ---- | :--------: | :---------: | :-----------: | :---: | :------: | :------------------------------------------------: |
| 2024 |   GPT-4o   |   OpenAI    | 69.91%（avg） |  --   |    --    |          https://arxiv.org/abs/2410.21276          |
| 2024 | BiomedGPT  |   Nat Med   | 56.35%（avg） |  --   |    --    |          https://arxiv.org/abs/2305.17100          |
| 2024 | Gemini Pro |     ACL     | 63.13%（avg） |  --   |    --    | https://aclanthology.org/2025.findings-acl.981.pdf |



#### 2.2.1.3 YEAR 2023

| Year |    Model    | Publication |                  VQA-RAD                   |                    SLAKE                     |           PATH-VQA           |                      Link                       |
| :--: | :---------: | :---------: | :----------------------------------------: | :------------------------------------------: | :--------------------------: | :---------------------------------------------: |
| 2023 | PubMedCLIP  |     ACL     | 60.1%（open）、80%（closed）、72.1%（avg） | 78.4%（open）、82.5%（closed）、80.1%（avg） |              --              | https://aclanthology.org/2023.findings-eacl.88/ |
| 2023 | MedFlamingo |    Arxiv    |      20%（Exact-match）、61.01%(avg)       |                      --                      |     30.3%（Exact-match）     |        https://arxiv.org/abs/2307.15189         |
| 2023 |  Flamingo   |    Arxiv    |             20%（Exact-match）             |                      --                      |     28.8%（Exact-match）     |        https://arxiv.org/abs/2307.15189         |
| 2023 |    LLaVA    |    Arxiv    |         50%(open)、65.07%(closed)          |         78.18%(open)、63.22%(closed)         | 7.74%(open)、63.20%(closed)  |        https://arxiv.org/pdf/2306.00890         |
| 2023 |  LLaVA-Med  |    Arxiv    |        61.52%(open)、84.19%(closed)        |         83.08%(open)、85.34%(closed)         | 37.95%(open)、91.21%(closed) |        https://arxiv.org/pdf/2306.00890         |
| 2023 | MiniGPT-v2  |    Arxiv    |               66.10%（avg）                |                      --                      |              --              |        https://arxiv.org/abs/2310.09478         |
| 2023 |   GPT-4v    |   OpenAI    |               58.47%（avg）                |                      --                      |              --              | https://cdn.openai.com/contributions/gpt-4v.pdf |
| 2023 |   GPT-4o    |   OpenAI    |               69.91%（avg）                |                      --                      |              --              |        https://arxiv.org/abs/2410.21276         |



#### 2.2.1.4 YEAR 2021

| Year | Model | Publication |  VQA-RAD   |   SLAKE    |               Link               |
| :--: | :---: | :---------: | :--------: | :--------: | :------------------------------: |
| 2021 | CLIP  |    Arxiv    | 65.4%(avg) | 77.2%(avg) | https://arxiv.org/abs/2112.13906 |



### 2.2.2. Robustness model

#### 2.2.2.1 YEAR 2025

| Year |     Model     | Publication |           VQA-RAD            |            SLAKE             | VQA-RAD-CP | SLAKE-CP |                             Link                             |
| :--: | :-----------: | :---------: | :--------------------------: | :--------------------------: | :--------: | :------: | :----------------------------------------------------------: |
| 2025 |   CIMB-MVQA   |   MICCAI    |            79.42             |            85.09             |     --     |    --    | https://www.sciencedirect.com/science/article/abs/pii/S1361841525003962 |
| 2025 |     CEDO      |    IJCAI    |            67.41             |            83.41             |   92.07    |  79.27   |               https://arxiv.org/abs/2506.17903               |
| 2025 |   Med-BiasX   |   MICCAI    |            67.42             |            82.47             |   91.48    |  78.33   | https://link.springer.com/chapter/10.1007/978-3-032-05185-1_36 |
| 2025 | LLaVA-Med+CCL |   MICCAI    | 65.0（open）、88.2（closed） | 83.8（open）、88.5（closed） |     --     |    --    | https://link.springer.com/chapter/10.1007/978-3-032-05141-7_32 |



#### 2.2.2.2 YEAR 2024

| Year | Model | Publication | VQA-RAD | SLAKE | VQA-RAD-CP | SLAKE-CP |                             Link                             |
| :--: | :---: | :---------: | :-----: | :---: | :--------: | :------: | :----------------------------------------------------------: |
| 2024 | MMQL  |   MICCAI    |  77.16  | 79.26 |     --     |    --    | https://link.springer.com/chapter/10.1007/978-3-031-72086-4_45 |



#### 2.2.2.2 YEAR 2023

| Year |  Model   | Publication | VQA-RAD | SLAKE | VQA-RAD-CP | SLAKE-CP |                             Link                             |
| :--: | :------: | :---------: | :-----: | :---: | :--------: | :------: | :----------------------------------------------------------: |
| 2023 |  DeBCF   |   MICCAI    |   --    | 82.6  |     --     |   34.2   | https://link.springer.com/chapter/10.1007/978-3-031-43895-0_36 |
| 2023 | MedCFVQA |   MICCAI    |  57.4   | 89.2  |    75.5    |   43.0   | https://link.springer.com/chapter/10.1007/978-3-031-43895-0_36 |
| 2023 |   RAMM   |     ACM     |  78.27  | 86.05 |     --     |    --    |      https://dl.acm.org/doi/abs/10.1145/3581783.3611830      |

