# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview
This project performs an end-to-end analysis of customer shopping behavior for a retail company to identify purchasing trends, customer loyalty patterns, and key revenue drivers. The analysis leverages Python for data preparation, SQL for structured business insights, and Power BI for interactive visualization to support data-driven marketing and product strategy decisions.

---

## 🎯 Business Problem
A leading retail company aims to better understand changes in customer purchasing behavior across demographics, product categories, and sales channels. Management is particularly interested in identifying how factors such as discounts, reviews, seasonality, and payment preferences influence customer decisions and repeat purchases.

**Core Business Question:**  
*How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?*

---

## 🛠️ Tech Stack
- **Python**: Pandas, NumPy (data cleaning & feature engineering)
- **SQL**: PostgreSQL (data analysis & business queries)
- **Power BI**: Interactive dashboard & reporting
- **Jupyter Notebook**: Data preparation and analysis
- **Git/GitHub**: Version control and project hosting

---

## 🔄 Project Workflow

### 1️⃣ Data Preparation & Modeling (Python)
- Cleaned and standardized raw customer shopping data
- Handled missing values and data inconsistencies
- Engineered analytical features such as:
  - Customer segments (New, Returning, Loyal)
  - Age groups
  - Purchase frequency indicators
- Prepared structured datasets for SQL analysis and visualization

---

### 2️⃣ Data Analysis (SQL – PostgreSQL)
- Designed structured tables simulating retail transactions
- Wrote optimized SQL queries using:
  - Aggregations and subqueries
  - Common Table Expressions (CTEs)
  - Window functions
- Key analyses included:
  - Revenue contribution by gender and age group
  - Product and category performance
  - Discount usage and its impact on spending
  - Subscription behavior among repeat buyers
  - Customer loyalty and purchase frequency patterns

---

### 3️⃣ Visualization & Dashboard (Power BI)
- Built an interactive Power BI dashboard featuring:
  - KPI cards (Total Customers, Average Purchase Value, Average Rating)
  - Revenue analysis by demographic segments
  - Top-performing products and categories
  - Discount usage and customer segmentation
- Enabled slicers and filters for dynamic business exploration

**Power BI Dashboard**

![Customer Behavior Dashboard](Customer_Behavior_Dashboard.png)


---

## 📊 Key Insights
- Repeat and loyal customers contribute significantly higher revenue than new customers
- Discounts increase purchase frequency, but effectiveness varies by product category
- Higher product review ratings are associated with stronger purchase likelihood
- Certain demographic segments show stronger engagement and loyalty trends

---

## 💡 Business Recommendations
- Focus marketing campaigns on returning and loyal customers with personalized offers
- Optimize discount strategies for high-performing categories rather than applying blanket discounts
- Leverage customer reviews and ratings to improve conversion rates
- Align product and pricing strategies with high-engagement demographic segments

---

## 📁 Repository Structure
```
customer_shopping_behavior/
│
├── notebooks/
│   └── Customer_Behavior_data_engineering.ipynb
├── sql/
│   └── Customer_Behavior_SQL_Queries.sql
├── dashboard/
│   └── Customer_Behavior_Dashboard.pbix
├── reports/
│   ├── Customer Shopping Behavior Report.pdf
│   └── Customer-Shopping-Behavior-Analysis.pptx
└── README.md
```

---

## 👤 Author
**Surendra Kumar Ahirwar**  
B.Tech, Computer Science & Engineering  
Indian Institute of Technology, Kanpur
---