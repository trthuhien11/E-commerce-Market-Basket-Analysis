# E-commerce Market Basket Analysis & Product Recommendation

## 1. Project Overview

This project focuses on analyzing e-commerce transaction data to identify purchasing patterns and discover relationships between products. Using Python and PySpark, the project applies association rule mining techniques to generate product recommendations and support data-driven business decisions.

The analysis is conducted on a dataset containing **152,811 transaction records**.

## 2. Project Objectives

- Analyze customer purchasing behavior and transaction patterns.
- Identify frequently purchased product combinations.
- Discover associations between products using data mining algorithms.
- Generate product recommendation insights.
- Suggest potential cross-selling and up-selling strategies.

## 3. Tools & Technologies

- **Programming Language:** Python
- **Big Data Processing:** PySpark
- **Data Analysis:** Pandas, NumPy
- **Algorithms:** Apriori, FP-Growth
- **Development Environment:** Google Colab

## 4. Project Workflow

1. **Data Preprocessing:** Clean and prepare transaction data for analysis.
2. **Exploratory Data Analysis (EDA):** Explore transaction characteristics and purchasing patterns.
3. **Feature Engineering:** Transform transaction data into a suitable format for association rule mining.
4. **Association Rule Mining:** Apply Apriori and FP-Growth algorithms to discover product associations.
5. **Rule Evaluation:** Evaluate discovered rules using Support, Confidence, and Lift.
6. **Business Recommendations:** Derive insights and propose cross-selling and up-selling strategies.

## 5. Key Concepts

- **Support:** Measures how frequently an itemset appears in transactions.
- **Confidence:** Measures the likelihood of purchasing one product when another product is purchased.
- **Lift:** Evaluates the strength of association between products compared with random co-occurrence.

## 6. Expected Business Applications

- Identify products that are frequently purchased together.
- Support product bundling and promotional strategies.
- Improve cross-selling and up-selling opportunities.
- Provide insights for product recommendation strategies.

## 7. Repository Structure

```text
E-commerce-Market-Basket-Analysis/
│
├── Project_1.ipynb
└── README.md
```

## 8. Project Deliverable

An exploratory and analytical notebook demonstrating data preprocessing, association rule mining, product relationship analysis, and business-oriented recommendations.
