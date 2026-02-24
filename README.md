# Customer Churn Prediction with SHAP Interpretability

## 📌 Project Overview

This project builds a **machine learning model** to predict customer churn and explains model decisions using **SHAP (SHapley Additive Explanations)**.

The objective is not only to achieve good predictive performance but also to understand **why** the model makes certain predictions.

---

## 🎯 Objectives

* Build a tree-based machine learning model for churn prediction
* Achieve strong performance (AUC score ≥ 0.80)
* Apply SHAP for:

  * Global interpretability
  * Local interpretability
  * Feature interaction analysis
* Extract business insights from model explanations

---

## 📊 Dataset

**Dataset:** Telco Customer Churn

The dataset contains customer information such as:

* Demographics
* Subscription details
* Billing information
* Services used

**Target Variable:**

* `Churn` (Yes / No)

---

## 🧱 Project Workflow

### 1. Data Loading

* Load dataset using pandas
* Inspect data structure and missing values

### 2. Data Preprocessing

* Remove unnecessary columns (e.g., customerID)
* Convert target column to binary
* Handle missing values
* Convert `TotalCharges` to numeric
* Apply one-hot encoding using `pd.get_dummies()`

### 3. Train-Test Split

* Split dataset into training and testing sets (80–20 ratio)

### 4. Model Training

* Model used: **XGBoost Classifier**
* Train model on processed training data

### 5. Model Evaluation

* Metric: **ROC-AUC Score**
* Evaluate performance using predicted probabilities

### 6. SHAP Interpretability

* Create SHAP TreeExplainer
* Generate:

  * SHAP Summary Plot (global feature importance)
  * SHAP Bar Plot
  * Waterfall / Force plots (local explanation)
  * Dependence plots (feature interaction)

### 7. Business Insights

Insights are derived from SHAP analysis to understand:

* Key drivers of churn
* Risk factors influencing customers
* Actionable business strategies

---

## 🧠 Why SHAP?

SHAP provides:

* Model transparency
* Feature contribution analysis
* Explanation of individual predictions
* Better trust and interpretability of ML models

---

## 🧪 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* SHAP
* Matplotlib

---

## 📦 Installation

Install required libraries:

```bash
pip install pandas numpy scikit-learn xgboost shap matplotlib
```

---

## ▶️ How to Run

1. Download the dataset.
2. Place the CSV file inside the project folder.
3. Open the Jupyter Notebook.
4. Run all cells sequentially.

---

## 📈 Expected Results

* AUC score around **0.82 – 0.86** (may vary slightly)
* Clear understanding of top churn drivers using SHAP

---

## 📂 Project Structure

```
project/
│
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── churn_prediction.ipynb
├── README.md
└── requirements.txt
```

---

## 🏆 Key Learning Outcomes

* Building interpretable ML models
* Using SHAP for explainability
* Understanding feature importance beyond accuracy
* Extracting business insights from ML predictions

---

## 👩‍💻 Author

Swaritha

---
