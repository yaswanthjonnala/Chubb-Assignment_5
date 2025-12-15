# 📊 Enterprise-Grade Power BI Report Design

## 📌 Project Overview

This project demonstrates an end-to-end **Sales Analytics solution using Power BI**, covering data preparation, data modeling, DAX measures, interactive dashboards, and Power BI Service features such as dashboards, alerts, and Q&A.

The report is designed to help business users analyze **sales performance, profitability, trends, targets, and product-level insights** through interactive visuals.

---

## 🗂️ Datasets Used

The following datasets were used in this project:

1. **Sales (FactSales)**

   * Transaction-level sales data
   * Key fields: OrderDate, Sales, Profit, Quantity, ProductID, CustomerID, RegionID

2. **Customers (DimCustomer)**

   * Customer master data
   * Fields: CustomerID, CustomerName, Segment, Country, State

3. **Products (DimProduct)**

   * Product master data
   * Fields: ProductID, ProductName, Category, SubCategory, UnitPrice

4. **Regions (DimRegion)**

   * Sales region details
   * Fields: RegionID, RegionName, Country, SalesManager, State

5. **Targets (FactTargets)**

   * Monthly sales and profit targets
   * Fields: Month, Year, RegionID, TargetSales, TargetProfit

---

## 🔄 Data Preparation (Power Query)

* Removed duplicate records where required
* Renamed tables and columns for clarity
* Ensured correct data types (Whole number, Decimal, Date)
* Handled null values
* Created calculated date fields where required

All transformations were performed using **Power Query Editor**.

---

## 🧩 Data Model (Star Schema)

The data model follows a **star schema** design:

* **Fact Tables**: FactSales, FactTargets
* **Dimension Tables**: DimCustomer, DimProduct, DimRegion, DimDate

### Relationships:

* FactSales → DimCustomer (CustomerID)
* FactSales → DimProduct (ProductID)
* FactSales → DimRegion (RegionID)
* FactSales → DimDate (OrderDate)
* FactTargets → DimRegion (RegionID)
* FactTargets → DimDate (TargetDate)

This structure ensures correct aggregation and optimal performance.

---

## 🧮 Measures Created (DAX)

Key measures were created using DAX:

* Total Sales
* Total Profit
* Total Quantity
* Target Sales
* Target Profit
* Sales Achievement %
* Year-over-Year Growth %
* Sales YTD

All measures were organized in a dedicated **Measures table** for better maintainability.

---

## 📄 Report Pages

### 1️⃣ Executive Dashboard

* KPI Cards: Total Sales, Total Profit, Target Sales, Sales Achievement %
* Sales by Category (Donut Chart)
* Monthly Sales Trend (Line Chart)
* Category Rank (Stacked Column Chart)
* Interactive slicers (Year, Category, Region)

### 2️⃣ Sales Trend Analysis

* Monthly and yearly sales trends
* Comparison across years
* Target vs Actual analysis

### 3️⃣ Product Performance

* Matrix showing Category → Product-level performance
* Conditional formatting for Sales and Profit
* Top-N product analysis

### 4️⃣ Product Detail (Drill-through)

* Detailed view for individual products
* Sales and profit trends for selected product

---

## 🎛️ Interactivity Features

* Report-level slicers synced across pages
* Edit interactions configured to avoid incorrect filtering
* Drill-through enabled from Product Performance to Product Detail page

---

## ☁️ Power BI Service Features (Step 8)

### ✔ Publish to Power BI Service

* Report published to Power BI Service workspace

### ✔ Dashboard Creation

* Key visuals pinned to create a **Sales Performance Dashboard**
* KPI cards function as KPI tiles

### ✔ Dashboard Actions

* Clicking KPI tiles navigates users to detailed report pages

### ✔ Alerts on KPIs

* Alerts configured on KPI tiles to notify threshold breaches

### ✔ Q&A (Explore)

* Q&A / Explore feature used to analyze data using natural language-style exploration

---

## 🧠 Key Learnings

* Importance of clean data modeling (star schema)
* Correct use of DAX measures
* Effective dashboard design principles
* Using Power BI Service features for monitoring and alerts
* Interactive analytics using slicers, drill-through, and Q&A

---

## ✅ Conclusion

This project delivers a complete **Enterprise-Grade Power BI analytics solution**, enabling stakeholders to monitor performance, analyze trends, and make data-driven decisions efficiently.

---

📌 **Tools Used:** Power BI Desktop, Power BI Service
📌 **Skills Demonstrated:** Data Modeling, Power Query, DAX, Visualization, Dashboarding
