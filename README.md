#  Healthcare Predictive Analytics — Diabetes Detection

## Objective
Predict the risk of diabetes in patients using Machine Learning classification models
based on medical diagnostic measurements.

## Dataset
Pima Indians Diabetes Dataset — UCI / Kaggle
- 768 patients, 8 medical features
- Target: Outcome (1 = Diabetes, 0 = No Diabetes)

## Tools & Libraries
Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn

##  Models Used
- Logistic Regression
- Random Forest  (Best Model)
- XGBoost

## Results
| Model | Accuracy | Recall | ROC-AUC |
|-------|----------|--------|---------|
| Logistic Regression | 70.78% | 50.00% | 0.8130 |
| Random Forest | 77.92% | 61.11% | 0.8179 |
| XGBoost | 75.97% | 61.11% | 0.8081 |

##  Key Findings
- Glucose level is the strongest predictor of diabetes
- Higher BMI significantly increases diabetes risk
- Older patients are at higher risk
- Family history (DiabetesPedigreeFunction) plays an important role

##  Ethical Considerations
- Dataset is fully anonymized — no personally identifiable information
- Model is intended as a decision support tool, not a replacement for medical diagnosis
- Class imbalance acknowledged — Recall used as primary metric to minimize missed cases
- Medical decisions should always involve qualified healthcare professionals

##  Project Structure
healthcare-predictive-analytics/
│
├── data/
│   └── diabetes.csv
├── notebooks/
│   └── healthcare_analysis.ipynb
├── models/
│   ├── rf_model.pkl
│   ├── xgb_model.pkl
│   └── scaler.pkl
├── visuals/
│   ├── 01_diabetes_distribution.png
│   ├── 02_glucose_vs_diabetes.png
│   ├── 03_bmi_vs_diabetes.png
│   ├── 04_age_vs_diabetes.png
│   ├── 05_correlation_heatmap.png
│   ├── 06_model_comparison.png
│   ├── 07_roc_curve.png
│   ├── 08_confusion_matrices.png
│   └── 09_feature_importance.png

## How to Run
pip install -r requirements.txt
jupyter notebook notebooks/healthcare_analysis.ipynb

## Related Project
Customer Churn Prediction — https://github.com/yvsharshith01/customer-churn-prediction
