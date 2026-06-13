# Sales Performance Dashboard. Data Visualization Project

## Overview
A Power BI dashboard analyzing a 1,200-order sales dataset (Jan 2023 – Jun 2025), built as the optional Data Visualization mastery project for the DecodeLabs Data Analytics Internship (Batch 2026). The focus is on data storytelling. translating raw transaction data into a boardroom-ready executive summary.

## Dashboard Title
"Q1 2023 – Q2 2025 Sales Performance Dashboard: Operational Risk Outweighs Revenue Stability"

## Key Insight
Revenue is stable (₦1.26M total, ₦1,054 average order value) and evenly distributed across products and payment methods. However, only 19.25% of orders are successfully delivered. 41% end in cancellation or return. Revenue generation is not the problem; order fulfillment is.

## Tools Used
- Power BI Desktop (data modeling, DAX, visualization)
- Power Query (data cleaning, MonthYear column creation)
- Excel (source dataset)

## Dataset
1,200 rows × 14 columns covering OrderID, Date, CustomerID, Product, Quantity, UnitPrice, PaymentMethod, OrderStatus, ReferralSource, TotalPrice, and more.

## Dashboard Components
- KPI Cards: Total Revenue, Total Orders, Average Order Value, % Orders Delivered (DAX measure)
- Monthly Revenue Trend (Line Chart)
- Order Status Breakdown (Bar Chart). flags the fulfillment crisis
- Revenue by Product (Bar Chart)
- Referral Source Distribution (Treemap)
- Revenue by Payment Method (Bar Chart)

## Design Principles Applied
- Chart type matched to business question (Architect)
- Data-ink ratio maximized. No chartjunk, direct labeling, single accent color (Editor)
- Action titles stating conclusions; SCR (Situation–Complication–Resolution) narrative structure (Storyteller)

## Files in This Repository
- Sales_Performance_Dashboard.pbix — Power BI source file
- Dataset_for_Data_Analytics.xlsx — source dataset
- Project4_Dashboard_Documentation.docx . full build documentation
- dashboard_screenshot.png. exported dashboard image

## Author
Ezekiel Ekuma | [LinkedIn](https://www.linkedin.com/) | [X](https://x.com/jakesekuma_)
