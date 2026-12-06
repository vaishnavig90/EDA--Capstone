
# Consumer Lending Risk Insights Through Data-Driven Analytics

## 📌 Project Overview

Consumer Lending Risk Insights Through Data-Driven Analytics is a data analytics project focused on understanding applicant characteristics and historical loan application behaviour associated with repayment difficulties.

The project combines current applicant information with previous loan application records to perform data cleaning, exploratory data analysis (EDA), customer-level feature engineering, and statistical hypothesis testing.

The goal is to identify meaningful patterns, generate business insights, and support responsible credit risk monitoring.

## 🎯 Problem Statement

Financial institutions face challenges in understanding repayment difficulties among loan applicants.

Applicant financial information and historical loan application records contain valuable insights, but these patterns may remain unidentified without systematic analysis.

This project investigates applicant characteristics and previous lending behaviour to understand their relationships with repayment difficulties and derive data-driven insights for responsible credit risk assessment.

## 🎯 Project Objectives

- Understand applicant financial and demographic characteristics.
- Identify patterns associated with repayment difficulties.
- Perform data quality assessment and preprocessing.
- Conduct exploratory data analysis across lending datasets.
- Analyse previous loan application behaviour.
- Create customer-level historical features.
- Integrate applicant and historical loan information.
- Perform statistical hypothesis testing.
- Generate business insights and recommendations.

## 📂 Datasets

The project uses two primary datasets and a supplementary metadata file.

| Dataset | Records | Columns |
|---|---:|---:|
| Applicant Dataset | 307,511 | 122 |
| Previous Loan Applications | 1,670,214 | 37 |
| Metadata | Variable descriptions | — |

### Applicant Dataset

Contains applicant financial attributes, employment information, demographic characteristics, and repayment outcome.

The target variable:

- `0` – No recorded payment difficulties
- `1` – Recorded payment difficulties

### Previous Loan Applications Dataset

Contains historical loan application information, including application status, credit amount, annuity, goods price, and application decision details.

### Metadata

Provides descriptions of dataset attributes to support data understanding and feature interpretation.

## ⚙️ Project Workflow

### 1. Data Understanding

- Examined dataset dimensions, data types, and variable descriptions.
- Identified the target variable and common customer identifier.
- Understood the relationship between applicant and previous application datasets.

### 2. Data Cleaning and Preprocessing

- Analysed missing values and incomplete attributes.
- Removed selected high-missingness columns.
- Applied median imputation to selected numerical variables.
- Handled selected categorical missing values using `Unknown`.
- Converted special placeholder values such as `365243` into missing values where appropriate.
- Created missingness indicators for selected attributes.
- Assessed potential outliers using the IQR approach.
- Retained plausible extreme values to avoid unnecessary information loss.

The cleaned applicant dataset contains **307,511 records and 79 columns**.

### 3. Exploratory Data Analysis

Performed integrated EDA to understand:

- Numerical and categorical distributions.
- Applicant financial characteristics.
- Repayment outcome patterns.
- Relationships between financial variables and repayment outcomes.
- Multivariate patterns.
- Correlations among selected numerical attributes.
- Historical application behaviour.

### 4. Historical Feature Engineering

Previous application records were aggregated using the common customer identifier `SK_ID_CURR`.

Derived features included:

- Total previous applications.
- Previous application status counts.
- Approval and refusal rates.
- Average previous application amount.
- Average previous credit amount.
- Average previous annuity.
- Average previous goods price.
- Average installment-related values.
- Average historical decision timing.
- `HAS_PREVIOUS_LOAN` indicator.

### 5. Dataset Integration

- Aggregated historical applications at customer level.
- Merged historical features with applicant information.
- Used a left join on `SK_ID_CURR`.
- Retained all applicant records.
- Handled applicants without previous applications appropriately.
- Validated the merge to avoid unintended row multiplication.

### 6. Statistical Hypothesis Testing

Five statistical tests were performed using a significance level of 0.05.

| Analysis | Statistical Test |
|---|---|
| Income vs repayment outcome | Welch's t-test |
| Gender vs repayment outcome | Chi-square test |
| Education vs repayment outcome | Chi-square test |
| Previous rejection history vs repayment outcome | Chi-square test |
| Income across education groups | One-way ANOVA |

## 📊 Key Findings

- Average income did not show a statistically significant difference between applicants with and without recorded payment difficulties.
- Gender and education categories showed statistically significant associations with repayment outcomes in the analysed dataset.
- Previous loan rejection history showed a statistically significant association with current repayment outcomes.
- Applicants with previous rejection history had an observed payment difficulty rate of **10.32%**, compared with **6.98%** among applicants without previous rejection history.
- Average income differed significantly across education categories.
- Combining current applicant information with historical application features provided a broader analytical view.

Statistical associations do not establish causation. Demographic findings are descriptive and must not be converted into discriminatory lending criteria.

## 💡 Business Recommendations

- Use multiple relevant financial indicators for risk assessment rather than relying on a single variable.
- Strengthen historical loan portfolio monitoring.
- Examine previous application behaviour as analytical context.
- Validate identified patterns using additional data and suitable predictive modelling.
- Follow fairness, regulatory, and responsible lending practices.
- Conduct further validation before operational implementation.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

