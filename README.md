
# Customer Churn Prediction Using Machine Learning

## Project Overview

Customer Churn Prediction is a Machine Learning project designed to identify telecom customers who are likely to discontinue their services. By analyzing customer demographics, account information, and service usage patterns, this project helps businesses proactively identify potential churners, improve customer retention, and minimize revenue loss.

The project utilizes advanced Gradient Boosting algorithms such as **CatBoost** and **LightGBM**, along with extensive Exploratory Data Analysis (EDA), Feature Engineering, and Hyperparameter Optimization to achieve effective prediction performance.

## Project Features

- Predict customer churn probability
- Advanced Exploratory Data Analysis (EDA)
- Data visualization and analysis
- Feature engineering and preprocessing pipeline
- CatBoost and LightGBM model training
- Hyperparameter tuning using Optuna
- Model evaluation using Accuracy, Precision, Recall, F1-Score, and ROC-AUC
- Feature Importance Analysis
- Business-focused insights for customer retention

## Business Problem

Customer retention is significantly more cost-effective than acquiring new customers. Telecom companies face high customer attrition due to service issues, pricing concerns, and competitive offerings.

This project helps organizations:

- Identify customers at risk of churn
- Understand key churn drivers
- Improve customer retention strategies
- Reduce customer acquisition costs
- Increase customer lifetime value

## Technologies Used

### Programming Language

- Python 3.10

### Libraries

| Category | Technologies |
|---|---|
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn, Plotly |
| Machine Learning | Scikit-learn |
| Gradient Boosting | CatBoost, LightGBM |
| Hyperparameter Optimization | Optuna |
| Model Visualization | Graphviz |

## Dataset Information

**Dataset:** Telco Customer Churn Dataset

| Attribute | Value |
|---|---|
| Records | 7,043 |
| Features | 21 |
| Target Variable | Churn (Yes / No) |
| Problem Type | Binary Classification |

### Important Features

- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Internet Service
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges

## Project Structure

```text
Customer-Churn-Prediction/
│
├── Telco-Customer-Churn-Prediction.ipynb
├── Telco-Customer-Churn.csv
├── requirements.txt
│
├── models/
│
├── outputs/
│
└── README.md
```

## System Requirements

### Hardware Requirements

| Component | Requirement |
|---|---|
| Processor | Intel i5/i7 or equivalent |
| Minimum RAM | 8 GB |
| Recommended RAM | 16 GB |
| Free Disk Space | 2 GB |
| GPU | Optional NVIDIA GPU |

### Software Requirements

- Python 3.10
- Jupyter Notebook / JupyterLab
- VS Code / PyCharm (Optional)
- Git

## Dataset Setup

Download or obtain the following dataset:

**Telco-Customer-Churn.csv**

Place the dataset in the project root directory:

```text
Customer-Churn-Prediction/
│
├── Telco-Customer-Churn-Prediction.ipynb
├── Telco-Customer-Churn.csv
```

For a custom dataset, replace the dataset path inside the notebook:

```python
df = pd.read_csv("Your_New_Dataset.csv")
```

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/vinay23is/Customer-Churn-Prediction-System
cd Customer-Churn-Prediction
```

### 2. Create Virtual Environment

**Windows**

```bash
py -3.10 -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3.10 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Jupyter Kernel

```bash
pip install ipykernel
python -m ipykernel install --user --name=venv
```

## Running the Project Locally

### 1. Start Jupyter Notebook

```bash
jupyter notebook
```

Alternatively, start JupyterLab:

```bash
jupyter lab
```

### 2. Open Notebook

Open the following notebook:

`Telco-Customer-Churn-Prediction.ipynb`

### 3. Run All Cells

Execute the notebook sequentially or click **Run All**.

The notebook will:

1. Load and preprocess the dataset
2. Perform Exploratory Data Analysis (EDA)
3. Apply feature engineering
4. Train CatBoost and LightGBM models
5. Tune hyperparameters using Optuna
6. Evaluate model performance
7. Generate churn predictions
8. Display feature importance and visualizations

## Model Evaluation Metrics

The models are evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Average Precision Score
- Precision-Recall Curve
- Confusion Matrix

### Performance Highlights

| Metric | Performance |
|---|---|
| Accuracy | 80%+ |
| ROC-AUC | 0.85+ |
| Average Precision Score | 0.659 |

## Key Business Insights

1. **Contract Type:** Customers with month-to-month contracts are more likely to churn.
2. **Customer Tenure:** Customers with shorter tenure have a higher probability of churn.
3. **Monthly Charges:** Higher monthly charges can increase churn probability.
4. **Online Security:** Customers without Online Security tend to exhibit higher churn rates.
5. **Technical Support:** Customers without Tech Support show increased churn tendencies.
6. **Value-Added Services:** Additional services can contribute to improved customer retention.

### Business Recommendations

- Identify and target high-risk customers with personalized retention offers.
- Encourage long-term contracts through loyalty benefits.
- Provide targeted discounts to customers with high monthly charges.
- Promote additional services such as Online Security and Tech Support.
- Monitor customer behavior to identify early churn indicators.

## Project Outcomes

- Developed machine learning models for customer churn prediction.
- Identified important factors influencing customer churn.
- Applied advanced Gradient Boosting algorithms.
- Optimized model performance using Optuna.
- Generated actionable business insights to improve customer retention.
