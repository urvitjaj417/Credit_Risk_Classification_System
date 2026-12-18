# 🏦 Credit Risk Classification System

## 📌 Overview
This project implements a portfolio machine learning prototype to predict loan default risk using the German Credit dataset.  
The system is designed to prioritize **recall on high-risk applicants** to minimize financial loss.

---

## 🎯 Business Objective
Financial institutions face significant losses due to loan defaults.  
The objective of this project is to:

- Automatically classify loan applicants as low-risk or high-risk
- Achieve ≥75% recall on defaulters
- Demonstrate a candidate model for further validation before deployment

---

## 📊 Dataset
- Source: German Credit Dataset
- Total Samples: 1000
- Target Variable:
  - `0` → Good Credit
  - `1` → Default Risk

Features include:
- Age
- Job
- Housing
- Saving Accounts
- Checking Account
- Credit Amount
- Duration
- Purpose

---

## 🛠 Machine Learning Pipeline

### 1️⃣ Data Preprocessing
- Missing value handling
- One-hot encoding of categorical features
- Feature scaling (for Logistic Regression)
- Train-test split with stratification

### 2️⃣ Feature Engineering
- Credit-to-Duration Ratio
- Age Group Segmentation
- Account Stability Score
- High-Risk Purpose Indicator

### 3️⃣ Models Implemented
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

### 4️⃣ Model Tuning
- 5-fold Cross Validation
- Hyperparameter tuning using GridSearchCV
- Recall used as primary optimization metric

---

## 📈 Model Performance

| Model | Recall | ROC-AUC |
|-------|--------|----------|
| Logistic Regression | ~0.70 | ~0.75 |
| Decision Tree | ~0.72 | ~0.73 |
| Random Forest | **75%+** | ~0.80 |
| XGBoost | ~0.74 | ~0.82 |

✅ Final Selected Model: **Random Forest**

Threshold tuning was applied to improve recall performance.

---

## 🔬 Experiment Tracking
MLflow was used to:
- Log parameters
- Track metrics
- Store model artifacts
- Compare model runs

---

## 🚀 Deployment Strategy

Planned production setup:

- REST API using FastAPI
- Docker containerization
- Cloud deployment (AWS/GCP)
- Model monitoring (recall tracking)
- Data drift detection
- Retraining every 3 months

---

## 🧰 Tech Stack
- Python
- Scikit-learn
- XGBoost
- MLflow
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Run the credit-risk notebooks

1. Extract `T2_Project.zip`. The credit-risk notebooks are in `T2_Project_Urvit/Notebooks/`; the top-level `Model.ipynb` is a separate movie recommendation notebook.
2. From the extracted `T2_Project_Urvit` directory, copy the bundled CSV next to the notebooks: `cp Data/german_credit_data.csv.csv Notebooks/`. The doubled extension is the archive's actual filename and matches the notebook code.
3. Start Jupyter from the `Notebooks` directory and run the `EDA_Preprocessing`, `Model_Development`, and `Model_Evaluation` notebooks in that order. Install their imports in an isolated environment as needed.
4. Treat the results as a portfolio experiment, not as a production lending decision or a claim of validated deployment performance.
