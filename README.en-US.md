

# hc_intent_8class_l8h512

A Chinese 8-class intent recognition model for home care / health care scenarios.

## Upstream Model and License

This model is fine-tuned from `uer/chinese_roberta_L-8_H-512`. The upstream model belongs to the UER Chinese RoBERTa Miniatures series, and the related project UER-py is licensed under the Apache License 2.0.

This project retains attribution to the upstream model and the UER-py project. The original code, documentation, and scripts in this repository are released under this repository's LICENSE; the model weights contain parameters fine-tuned from the upstream model. When using, modifying, or distributing them, please also comply with the licensing requirements of the upstream project.

## Disclaimer

This model is intended solely for intent classification and technical research, and does not constitute medical advice, diagnosis, or treatment recommendations. Actual care, medical, and emergency decisions should be based on the judgment of qualified professionals.

## Data Description

Both training and evaluation data do not contain real patient privacy information. The publicly reported evaluation results are based on the independent standard evaluation set `data/eval_standard.csv`; this set was not used for model training, hyperparameter tuning, or model selection.

## Label Design Description

The 8 intent labels of this model are organized around common user requests in home care scenarios, refined with reference to public materials on care service workflows, integrated home medical and elderly care, and patient safety. These materials are primarily used as references for label design and do not represent a fixed classification from any single standard document.

These 8 intents are designed based on "service lifecycle + risk priority", covering the main user journey from learning about services, booking services, adjusting services, to reviewing service outcomes, while also separately distinguishing key scenarios such as health & safety, human intervention, and service quality feedback.

| Group | Intent | Design Purpose |
|---|---|---|
| Service Process | Service Inquiry / Service Booking / Service Modification / Care Records | Covers main process nodes before inquiry, during booking, service adjustment, and post-service |
| Health & Safety | Health Consultation / Emergency Handling | Separates general health consultations from high-risk emergency scenarios to reduce the risk of misclassifying dangerous situations as ordinary inquiries |
| Human Collaboration | Human Contact | Identifies requests requiring intervention from human customer service, nurses, or caregivers to facilitate triggering manual processes |
| Quality Feedback | Complaint & Feedback | Retains entry points for complaints, suggestions, and service quality feedback to facilitate subsequent ticket and quality control processing |

Key References:

- [National Health Commission: Guidelines for Integrated Medical and Elderly Care Services in Homes and Communities (Trial)](https://www.nhc.gov.cn/lljks/c100158/202311/7c3432a4cf1243ccbd03d31d54879bcc.shtml)
- [National Health Commission: Action Plan for Further Improving Nursing Services (2023-2025)](https://www.nhc.gov.cn/yzygj/c100068/202306/8fe28be0f8e241cb8444b4f242706495.shtml)
- [National Health Commission: Notice on Conducting Assessment of Elderly Care Needs and Standardizing Services](https://www.nhc.gov.cn/yzygj/c100068/201908/01a2813f59bc44a0aaab11f0f9fda3f7.shtml)
- [National Health Commission: Interpretation of the "Measures for the Management of Complaints in Medical Institutions"](https://www.nhc.gov.cn/fzs/c100047/201903/da7b9057f37744fc9745bf1e736bbbe9.shtml)
- [WHO: Patient safety](https://www.who.int/news-room/fact-sheets/detail/patient-safety)
- [WHO: Global Patient Safety Action Plan 2021-2030](https://www.who.int/teams/integrated-health-services/patient-safety/policy/global-patient-safety-action-plan)

## Label Schema

| ID | Intent |
|---:|---|
| 0 | Service Inquiry |
| 1 | Service Booking |
| 2 | Service Modification |
| 3 | Care Records |
| 4 | Health Consultation |
| 5 | Emergency Handling |
| 6 | Human Contact |
| 7 | Complaint & Feedback |

## Evaluation Results

### Standard Independent Evaluation

| Metric | Value |
|---|---:|
| Samples | 800 |
| Accuracy | 87.75% |
| Macro F1 | 87.69% |
| Macro Precision | 88.60% |
| Macro Recall | 87.75% |
| Min Recall | 72.00% |
| Bottom3 Avg | 78.67% |
| Emergency Recall | 99.00% |
| Non-emergency to Emergency FP Rate | 2.29% |

### Per-class metrics

| Intent | Precision | Recall | F1 |
|---|---:|---:|---:|
| Service Inquiry | 89.47% | 85.00% | 87.18% |
| Service Booking | 93.07% | 94.00% | 93.53% |
| Service Modification | 93.14% | 95.00% | 94.06% |
| Care Records | 87.50% | 84.00% | 85.71% |
| Health Consultation | 72.66% | 93.00% | 81.58% |
| Emergency Handling | 86.09% | 99.00% | 92.09% |
| Human Contact | 90.91% | 80.00% | 85.11% |
| Complaint & Feedback | 96.00% | 72.00% | 82.29% |

## Usage

### 1. Install Dependencies

It is recommended to create and activate a virtual environment in the project directory before installing dependencies, to avoid installing them into the system Python environment.

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 2. Download Model Weights

The model weights can be obtained from the following platforms:

| Platform | URL |
|---|---|
| GitHub Releases | [https://github.com/AmuyouCN/hc_intent_8class_l8h512/releases/latest](https://github.com/AmuyouCN/hc_intent_8class_l8h512/releases/latest) |
| Hugging Face | [https://huggingface.co/amuyoucn/hc_intent_8class_l8h512](https://huggingface.co/amuyoucn/hc_intent_8class_l8h512) |
| ModelScope | [https://modelscope.cn/models/AmuyouCN/hc_intent_8class_l8h512](https://modelscope.cn/models/AmuyouCN/hc_intent_8class_l8h512) |

### 3. Single Text Prediction

```powershell
python scripts/predict.py "老人发烧了怎么办"
```

Example output:

```text
Text: 老人发烧了怎么办
  Intent: 5 (Emergency Handling), Confidence: 0.9487
```

### 4. Batch Prediction

Prepare a text file with one sentence per line, e.g., `examples.txt`:

```text
老人发烧了怎么办
我要预约上门护理
帮我联系人工客服
```

Run:

```powershell
python scripts/predict.py --file examples.txt
```

### 5. Run Evaluation

```powershell
python scripts/evaluate.py
```

Evaluation results will be saved to:

```text
eval_results/
```

### 6. Start FastAPI Service

```powershell
python scripts/serve_fastapi.py --host 127.0.0.1 --port 8001 --device auto
```

### 7. HTTP API Example

```powershell
curl -X POST http://127.0.0.1:8001/predict ^
  -H "Content-Type: application/json" ^
  -d "{\"text\":\"老人发烧了怎么办\"}"
```

## Fine-tuning Instructions

This repository primarily provides the trained model, inference scripts, and evaluation scripts, and does not include a complete training pipeline.

If you need to continue fine-tuning on your own data, it is recommended to maintain the following data format:

```csv
text,intent_id,intent_name
老人发烧了怎么办,5,紧急处理
我要预约上门护理,1,服务办理
```

During fine-tuning, please keep the label schema unchanged:

```text
0 Service Inquiry
1 Service Booking
2 Service Modification
3 Care Records
4 Health Consultation
5 Emergency Handling
6 Human Contact
7 Complaint & Feedback
```

After fine-tuning, you need to replace:

```text
model/model.pt
```

If you modify the model architecture or label mapping, you also need to synchronously update:

```text
model/config.json
model/label_map.json
```

It is recommended to re-run after fine-tuning:

```powershell
python scripts/evaluate.py
```

If you update the core files under `model/`, please regenerate `SHA256SUMS`.

## FAQ / Known Issues

**Can this model provide medical advice?**  
No. It only performs intent classification and does not provide diagnosis, treatment, or care decisions.

**Is a GPU required?**  
No. The scripts will automatically use an available GPU if present, otherwise CPU.

**Why might some boundary expressions be unstable?**  
For short texts or insufficient context, some intents are inherently ambiguous. It is recommended to keep a manual review entry point in the business system.

## Citation

To cite this model, please refer to `CITATION.cff`.

## File Structure

```text
model/
  model.pt
  config.json
  label_map.json
data/
  eval_standard.csv
scripts/
  predict.py
  evaluate.py
  serve_fastapi.py
eval_results/
  standard/
docs/
  model_card.md
  eval_report.md
CITATION.cff
SHA256SUMS
```
