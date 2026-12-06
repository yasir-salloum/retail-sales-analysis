# Retail Sales Data Analysis

## Project Overview

This project focuses on analyzing retail sales data using Python to identify business trends, evaluate product performance, and understand factors affecting profitability.

The analysis was performed using the Sample Superstore dataset, which contains 9,994 records and 21 columns related to orders, customers, products, sales, discounts, and profits.

## Project Objectives

- Clean and preprocess the retail sales dataset.
- Perform Exploratory Data Analysis (EDA).
- Analyze sales and profit across product categories, sub-categories, regions, and time periods.
- Create new features using date information.
- Explore relationships between numerical variables through correlation analysis.
- Develop data-driven business recommendations.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## Analysis Performed

### 1. Data Cleaning and Preprocessing
- Checked for missing values and duplicate records.
- Converted date columns into datetime format.
- Examined numerical values and validated shipping dates.

### 2. Feature Engineering
Created additional features:
- Year
- Month
- Shipping Days

### 3. Exploratory Data Analysis
Analyzed:
- Sales and profit by product category.
- Profit margins by category.
- Sales and profit by region.
- Sales and profit by sub-category.
- Yearly and monthly sales and profit trends.

### 4. Correlation Analysis
Investigated relationships between:
- Sales
- Profit
- Quantity
- Discount
- Shipping Days

## Key Findings

- Technology generated the highest total sales and profit among the three main product categories.
- Furniture had a significantly lower profit margin of approximately 2.49%.
- The West region recorded the highest total sales and profit.
- Phones generated the highest sales among sub-categories, while Copiers generated the highest profit.
- Tables, Bookcases, and Supplies recorded negative total profits.
- Sales and Profit showed a moderate positive correlation (0.479).
- Discount and Profit showed a weak negative correlation (-0.219).

## Business Recommendations

- Review pricing and discount strategies to improve profitability.
- Investigate loss-making product sub-categories.
- Focus on high-performing product categories and regions.
- Use seasonal sales patterns to improve inventory and marketing planning.

## Limitations and Future Work

Customer clustering and predictive sales forecasting were not implemented in this stage. These analyses are planned as future extensions after studying the relevant machine learning techniques.

## Repository Contents

- `Retail_Sales_Analysis.ipynb` — Jupyter Notebook containing the analysis and visualizations.
- `Retail_Sales_Analysis_Report.docx` — Detailed project report.

## Project Status

Completed: Data Cleaning, Feature Engineering, Exploratory Data Analysis, Correlation Analysis, and Business Recommendations.

Planned: Customer Clustering and Sales Forecasting.
