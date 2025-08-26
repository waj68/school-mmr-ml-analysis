# 🏫 School MMR ML Analysis

**ML analysis of U.S. school-level vaccination coverage**  
This project applies machine learning to ~66,000 U.S. school-level records to predict which schools fall **below the 95% herd immunity threshold** for measles, mumps, and rubella (MMR).

---

👤 **Author:** Abdul Wajid, MBBS,  MSc (Epidemiology & Biostatistics), PhD (Epidemiology)  
📦 **Packaged:** August 2025  

---

## ⚙️ Tools
- Python (Pandas, Scikit-learn, Seaborn, Matplotlib)
- Models: Logistic Regression, Random Forest

---

## 🔑 Key Findings
- **~23% of schools** are below 95% MMR coverage (classified as at-risk).  
- Risk clusters in **small schools** and **specific states** (e.g., Arkansas, North Dakota).  
- **Random Forest outperforms Logistic Regression** (ROC-AUC: 0.80 vs 0.78).  
- Enrollment size is the **strongest predictor** of outbreak risk.  

---

## 📊 Example Visuals

### 1. Distribution of MMR coverage
![MMR Coverage Distribution](outputs/figures/mmr_distribution.png)

### 2. Top 10 states by % of schools below 95%
![Top States Risk](outputs/figures/state_risk.png)

### 3. School enrollment vs MMR coverage
![Enrollment vs Coverage](outputs/figures/enrollment_vs_mmr.png)

### 4. ROC curve comparison
![ROC Curve](outputs/figures/roc_curve_comparison.png)

### 5. Feature importance (Random Forest)
![Feature Importance](outputs/figures/feature_importance.png)

---

## 📂 Dataset
- **Source:** [Kaggle – U.S. School Immunization Data (via Wall Street Journal)](https://www.kaggle.com/datasets/datainfiniti/us-school-immunization-data)  
- ⚠️ Due to size/licensing, the raw dataset is **not stored in this repo**.  
  Please download directly from Kaggle before running the notebook.

---

