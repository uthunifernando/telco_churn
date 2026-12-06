# Telco Customer Churn Prediction

CM2604 Machine Learning coursework (2026/27). Binary classification of customer churn
using KNN, Logistic Regression and Random Forest.

## Dataset
Telco Customer Churn (Kaggle): https://www.kaggle.com/datasets/blastchar/telco-customer-churn
File: `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`

## Project structure
    telco_churn/
    ├── data/         # dataset
    ├── notebooks/    # churn_prediction_complete.ipynb
    ├── images/       # generated plots
    ├── results/      # metrics, tuning results, saved model
    └── requirements.txt

## Setup
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt
    jupyter notebook

Open `notebooks/churn_prediction_complete.ipynb` and choose Run All.

## Notebook contents
EDA, cleaning, feature engineering, baseline models, hyperparameter tuning,
evaluation, threshold tuning, interpretation, fairness audit, drift monitoring.

## Results (20% held-out test set, threshold 0.5)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|-------|----------|-----------|--------|----|---------|
| KNN | 0.785 | 0.601 | 0.564 | 0.582 | 0.831 |
| Logistic Regression | 0.802 | 0.650 | 0.551 | 0.596 | 0.841 |
| Random Forest | 0.757 | 0.528 | 0.794 | 0.635 | 0.846 |

Selected model: Random Forest (best cross-validated ROC-AUC), with
n_estimators=500, max_depth=8, min_samples_leaf=5, max_features=log2,
class_weight=balanced. Tuned decision threshold: 0.545.

## Author
[Your name], [Student ID]

## GenAI acknowledgement
[Paste the template from page 11 of the coursework brief and fill it in]