# 📊 E-Commerce Sales Performance Dashboard | Power BI

An interactive Power BI dashboard analyzing e-commerce sales performance across regions, categories, and customer segments — built on a Superstore-style dataset (2023–2024).

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge)

---

## 🖼️ Dashboard Preview

> _Add a screenshot here — export your Power BI page as an image (File → Export → Export to image, or a snip) and drop it in this repo as `dashboard-preview.png`, then replace this line with:_
> `![Dashboard Preview](dashboard-preview.png)`

---

## 🎯 Overview

This dashboard gives stakeholders a single-page, at-a-glance view of e-commerce sales health — total revenue, profitability, order volume, and how performance breaks down by time, product category, customer segment, and region. It's designed to answer the kind of questions a sales or ops manager asks daily: *Are we growing month over month? Which category drives the most revenue? Which segment is most profitable? How does performance shift by region?*

## ⚙️ Key Features

| Visual | What it shows |
|---|---|
| 🟦 **KPI Cards** | Total Sales, Total Profit, and Total Orders at a glance |
| 📈 **Trend Line Chart** | Monthly Total Sales vs. Total Profit over time (2023–2024) |
| 📊 **Category Column Chart** | Total Sales broken down by product Category |
| 🥧 **Segment Pie Chart** | Total Sales share by Customer Segment |
| 🎛️ **Region Slicer** | Filters the entire page dynamically by Region |

## 💡 Key Insights

- 💰 **Total Sales: 4.04M** | **Total Profit: 479.49K** | **Total Orders: 2K**
- 🏆 **Technology** is the top-performing category by sales, generating roughly double the revenue of Furniture and well over Office Supplies
- 🧑‍🤝‍🧑 Sales are fairly evenly split across customer segments — **Consumer (34.2%)**, **Corporate (33.3%)**, and **Home Office (32.5%)**
- 📅 Monthly sales and profit both show seasonal peaks and dips across 2023–2024, useful for spotting high/low demand periods

## 🧮 Data Model & DAX

- Data table: `superstore_data`
- Core DAX measures: `Total Sales`, `Total Profit`, `Total Orders`
- Built using Power BI's Date Hierarchy (Year → Month) for time-based trend analysis
- All visuals are cross-filtered — clicking any chart or the Region slicer dynamically updates the rest of the page

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX measures, visualization
- **Superstore-style dataset** — sales, profit, category, segment, and region fields

## 🚀 How to View

1. Download `E-commerce_Sales_Dashboard.pbix` from this repo
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Interact with the Region slicer and charts to explore the data

## 👤 Author

**Vivek Goud**
Data Analyst | SQL | Python | Excel | Power BI | Data Cleaning | Data Visualization | BI Reporting
[GitHub](https://github.com/vivek-goud1)
