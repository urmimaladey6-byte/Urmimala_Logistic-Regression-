# Urmimala_Logistic-Regression-
Logistic Regression using python in Google collab 
# Loan Approval Prediction using Logistic Regression

A classification project that predicts whether a loan application will be approved, using Logistic Regression in Python (Google Colab).

**Name:** Urmimala Dey
**Enrollment No.:** 250120310227

---

## Problem Statement

Given details about a loan applicant, predict whether the loan will be approved.

- **Type:** Binary classification
- **Target column:** `approved` (Yes = 1, No = 0)
- **Model:** Logistic Regression (scikit-learn)

## Repository Contents

| File | Description |
|---|---|
| `Urmimala_Dey_250120310227_Logistic_Regression.ipynb` | Jupyter/Colab notebook with data cleaning, EDA, model training and evaluation |
| `urmimala_logistic_regression.xlsx` | Dataset (2000 rows, 9 columns) |
| `README.md` | Project description |

## Dataset

| Column | Description |
|---|---|
| `applicant_id` | Unique applicant identifier (dropped before modelling) |
| `age` | Age of the applicant |
| `annual_income_lakh` | Annual income in lakh |
| `credit_score` | Credit score of the applicant |
| `loan_amount_lakh` | Loan amount requested in lakh |
| `employment_years` | Years of employment |
| `existing_loans` | Number of existing loans |
| `employment_type` | Salaried or Self-employed |
| `approved` | Target: whether the loan was approved (Yes/No) |

## Workflow

**1. Data cleaning**
- Removed 26 duplicate rows
- Standardised `employment_type` spellings (for example `salaried`, `SALARIED`, ` Salaried` all became `Salaried`)
- Replaced invalid values with missing values: `age` outside 18 to 100 and `loan_amount_lakh` that was zero, negative or above 100
- Filled missing numeric values with the median and missing `employment_type` values with the mode
- Dropped `applicant_id` and converted the target `approved` from Yes/No to 1/0

**2. Exploratory data analysis**
- Class distribution of the target
- Credit score vs loan approved (box plot)
- Correlation heatmap

**3. Preprocessing**
- One-hot encoding of `employment_type` (`drop_first=True`)
- 80/20 train-test split (`random_state=42`, stratified on the target)
- Feature scaling with `StandardScaler` (fitted on training data only)

**4. Modelling and evaluation**
- Trained `LogisticRegression` on the training set
- Evaluated on the test set using accuracy and a classification report
- Compared actual vs predicted values
- Predicted approval for new custom inputs

## Results

On the 20% test set (395 records):

| Metric | Value |
|---|---|
| Accuracy | 0.97 |
| Precision (approved = 1) | 0.97 |
| Recall (approved = 1) | 0.97 |

## How to Run

1. Open [Google Colab](https://colab.research.google.com) and upload `Urmimala_Dey_250120310227_Logistic_Regression.ipynb` (File > Upload notebook).
2. Upload `urmimala_logistic_regression.xlsx` to the Colab session (Files panel on the left > Upload).
3. Run all cells (Runtime > Run all).

The notebook reads the dataset from `/content/urmimala_logistic_regression.xlsx`, which is where Colab places uploaded files.

## Libraries Used

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

