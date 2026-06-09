# Student Society Engagement & Retention Analysis
### Theory of Data Science (DS-211) — Term Project
**Ghulam Ishaq Khan Institute of Engineering Sciences and Technology**

**Authors:** Momin Taj (202309) · Munawwar Wahab (2024501)
**Supervisor:** Dr. Shahab Ansari
**Date:** April–May 2026

---

## Overview

This project applies a full machine learning pipeline to analyze student society engagement patterns and predict member retention at GIKI. Survey data was collected from active society members, preprocessed, augmented to 135 samples, and used to train classification, regression, and clustering models.

**Key result:** SVM achieved the best classification performance with Macro F1 = 0.8516 and 85.19% accuracy. Feature importance analysis identified recent event attendance (within 60 days) as the single strongest predictor of retention, accounting for 26.3% of model decisions.

---

## Repository Contents

| File | Description |
|------|-------------|
| `Society_Models2.ipynb` | Main notebook — all preprocessing, model training, evaluation, and clustering |
| `Society_Cleaned_Data_135rows.xlsx` | Cleaned dataset (10 real responses + 125 synthetic rows, 19 columns) |
| `Project_Proposal.docx` | Original project proposal with literature review and methodology plan |
| `Report_and_results.docx` | Final report with results, discussion, and recommendations |

---

## Problem Statement

Student societies at GIKI face declining event attendance, member disengagement after initial joining, and no data-driven tools for proactive retention management. This project builds a machine learning system to:

- Predict whether a student will remain **Active** or become **Inactive** (classification)
- Predict a student's self-reported **engagement score** on a 1–5 scale (regression)
- Identify natural **behavioral clusters** among members (unsupervised clustering)
- Surface the **key drivers** of retention through feature importance analysis

---

## Dataset

Data was collected via a structured Google Form survey distributed to GIKI society members.

- **Dataset size:** 135 rows
- **Features:** 19 columns including academic standing, department, gender, society type, attendance behavior, motivation and obstacle factors, and engineered features
- **Class balance:** Active (56 students, 41.5%) · Inactive (79 students, 58.5%)

### Engineered Features

| Feature | Definition |
|---------|-----------|
| `Attendance Rate` | Events attended ÷ total events organized (clipped 0–1) |
| `Participation Consistency` | Active months last 6 ÷ 6 |
| `Society Diversity Index` | 1 if member of more than one society, else 0 |
| `Recency Flag` | 1 if attended an event within the last 60 days, else 0 |

---

## Methodology

### Preprocessing
- Column headers standardized to snake_case
- Free-text fields mapped to controlled categories
- Numeric ranges converted to midpoint values
- Missing values median-imputed
- Leaky raw columns dropped before training (replaced by engineered features)

### Encoding & Scaling
- Ordinal encoding for Academic Standing
- Binary encoding for Gender
- One-hot encoding for Society Type, Department, Motivation Factor, Obstacle Factor
- Min-Max scaling for continuous features (fitted on training set only)
- Feature matrix: 35 input features after encoding

### Train/Test Split
80% training (108 rows) · 20% test (27 rows) · stratified on Retention Status · random seed 42

---

## Models & Results

### Classification (Target: Retention Status)

| Model | Accuracy | Macro F1 | ROC-AUC |
|-------|----------|----------|---------|
| **SVM (RBF) ★** | **85.19%** | **0.8516** | 0.8466 |
| Decision Tree | 85.19% | 0.8412 | 0.8722 |
| Gradient Boosting | 77.78% | 0.7699 | 0.8807 |
| KNN (k=7) | 77.78% | 0.7500 | 0.8580 |
| Logistic Regression | 74.07% | 0.7349 | 0.8352 |
| Random Forest | 74.07% | 0.7158 | 0.8835 |

### Regression (Target: Engagement Score 1–5)

All models returned negative R² due to the noisy, self-reported nature of the target variable and limited dataset size (~4 rows per feature). More real survey data is needed before regression is viable.

| Model | R² | RMSE |
|-------|----|------|
| Random Forest Reg. ★ | −0.1508 | 1.4248 |
| Ridge Regression | −0.3610 | 1.5495 |
| Linear Regression | −0.4107 | 1.5775 |
| Decision Tree Reg. | −0.9377 | 1.8489 |

### Clustering (K-Means, k=4)

Silhouette score: 0.367 · Davies-Bouldin index: 1.202

| Cluster | Profile |
|---------|---------|
| Core Members | High attendance rate, high consistency, recent attendance |
| Casual Participants | Moderate attendance, occasional participation |
| Event-Specific Attendees | Low consistency, selective attendance |
| Inactive Registrants | Low attendance, no recent events |

### Top Retention Drivers (Random Forest Feature Importance)

| Rank | Feature | Importance |
|------|---------|-----------|
| 1 | Recency Flag | 0.2630 |
| 2 | Attendance Rate | 0.0900 |
| 3 | Membership Duration Months | 0.0830 |
| 4 | Num Societies | 0.0540 |
| 5 | Participation Consistency | 0.0470 |

---

## Key Findings

- **Recency dominates:** Whether a student attended any event in the past 60 days is more than twice as predictive as any other feature. Society organizers should ensure no member goes more than 60 days without an attendance opportunity.
- **SVM is the recommended model** for retention prediction given this dataset size and dimensionality.
- **Regression requires more data:** A minimum of ~200 responses is recommended before engagement score regression becomes viable.
- **Four behavioral archetypes** exist in the member population, enabling differentiated outreach strategies by cluster.

---

## How to Run

### Requirements

```
Python 3.x
pandas
numpy
scikit-learn
imbalanced-learn
openpyxl
matplotlib
seaborn
jupyter
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn imbalanced-learn openpyxl matplotlib seaborn jupyter
```

### Running the Notebook

1. Clone the repository
2. Place `Society_Cleaned_Data_135rows.xlsx` in the same directory as the notebook
3. Launch Jupyter and open `Society_Models2.ipynb`
4. Run all cells in order (Cell 1 → Cell 13)

The notebook is fully self-contained and annotated — each cell includes a comment explaining what it does and why.

---

## Limitations

- Self-reported engagement scores introduce subjectivity that models cannot eliminate
- Survey response bias: students who completed the survey may be more engaged than average
- Results should be validated with a larger real dataset before deployment

---

## References

- Pedregosa et al. (2011). Scikit-learn: Machine Learning in Python. JMLR 12, 2825–2830.
- Breiman, L. (2001). Random Forests. Machine Learning, 45(1), 5–32.
- Cortes, C. & Vapnik, V. (1995). Support-Vector Networks. Machine Learning, 20(3), 273–297.
- Tinto, V. (1987). Leaving College. University of Chicago Press.
- Kuh et al. (2008). Unmasking the effects of student engagement. Journal of Higher Education, 79(5), 540–563.

Full references available in `Report_and_results.docx`.

---

*GIKI · Theory of Data Science DS-211 · 2026*
