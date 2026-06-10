## Telecom Customer Churn Prediction

A machine learning project to predict which telecom customers are likely to churn using demographic, account and service data. Three classification models were built, tuned and compared to identify the best performer for business use.

## Problem Statement

Customer churn is one of the biggest challenges in the telecom industry. Acquiring a new customer costs significantly more than retaining an existing one. This project builds a predictive model to identify at-risk customers early, enabling proactive retention strategies.

## Dataset

- Source: Telco_Customer_Churn Dataset
- Records: 7,043 customers
- Features: 21 (demographic, account, and service attributes)
- Target: Churn (Yes / No)

> Download the dataset from [Kaggle](https://www.kaggle.com/datasets/mosapabdelghany/telcom-customer-churn-dataset) 
> and place 'Telco-Customer-Churn.csv' in the root folder before running the notebook.

## Tools & Libraries

- Python, Jupyter Notebook
- Pandas, Numpy
- Matplotlib, Seaborn
- Scikit-learn (LogisticRegression, DecisionTreeClassifier, RandomForestClassifier, GridSearchCV)

## Project Structure
```
telecom-churn-prediction/
│
├── Telecom_Customer_Churn_Project.ipynb   # Main notebook
├── Telco-Customer-Churn.csv               # Dataset (download separately)
└── README.md
```
## Key Steps

1. EDA — Churn distribution, churn rate by contract type
2. Data Cleaning — Removed duplicates, fixed TotalCharges dtype, imputed missing values
3. Feature Engineering — 'pd.get_dummies' encoding, 'StandardScaler' for Logistic Regression
4. Model Building — Trained and tuned 3 models using GridSearchCV
5. Model Comparison — Evaluated on Accuracy, Precision, Recall, F1 Score
6. Feature Importance — Identified top churn drivers from Random Forest
7. Business Insights — Actionable recommendations based on model findings

## Model Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| Logistic Regression | 80.3% | 66.0% | 52.7% | 58.6% |
| Decision Tree | 74.2% | 50.8% | 78.2% | 61.6% |
| **Random Forest** | **76.9%** | **54.7%** | **74.2%** | **62.9%** |

Random Forest was selected as the final model — highest F1 Score (62.9%) 
with strong recall (74.2%), making it the best balance between catching 
churners and minimizing false alarms.

## Key Business Insights

- Tenure (17.3%) — Customers below 12 months are most at risk. 
  Strengthen onboarding and offer early loyalty incentives.
- Total & Monthly Charges (14.4% + 8.1%) — High-bill customers churn more. 
  Review pricing and offer bundled plans.
- Contract Type (11.5%) — Month-to-month customers churn at ~42% vs ~3% 
  for two-year contracts. Incentivize long-term contract upgrades.
- Fiber Optic Internet (8.2%) — Fiber customers show higher churn despite 
  paying more. Investigate service quality issues.

## How to Run

1. Clone the repository
   https://github.com/varunangaria/telecom-churn-prediction.git
2. Download the dataset from Kaggle and place it in the root folder
3. Open 'Telecom_Customer_Churn_Project.ipynb' in Jupyter Notebook
4. Run all cells top to bottom

## Author

Varun Angaria  
Telecom Integration Engineer transitioning to Data Analyst  
[GitHub](https://github.com/varunangaria) | [LinkedIn](https://www.linkedin.com/in/varun-angaria1998/)