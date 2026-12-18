# 📊 Sales MIS Dashboard – Advanced Excel Project

## Project Overview

A practical Sales Management Information System (MIS) reporting project developed using Microsoft Excel.

This project transforms raw sales transaction data into meaningful business insights through KPI calculations, sales analysis and management reporting.

| Details | Information |
|---|---|
| Project | Sales MIS Dashboard |
| Dataset | 800 Synthetic Sales Transactions |
| Period | January – November 2026 |
| Tool | Microsoft Excel |
| Domain | MIS Reporting & Business Analytics |

## Business Objectives

- Monitor sales revenue and profitability.
- Analyze regional sales performance.
- Track completed, pending and cancelled orders.
- Evaluate monthly sales trends.
- Monitor employee and product performance.
- Support management decision-making.

## Technical Skills

- Advanced Microsoft Excel
- Excel Tables
- SUMIFS and COUNTIFS
- IF and IFERROR
- KPI Calculations
- Conditional Formatting
- Data Analysis
- Charts and Reporting

## Project Files

| File | Description |
|---|---|
| Sales_MIS_Dashboard_Project01.xlsx | Main Excel workbook |
| Sales_MIS_Raw_Data.csv | Raw sales dataset |

## Workbook Structure

1. Dashboard – Sales KPI overview
2. Raw_Data – Transaction records
3. Employee_Master – Employee details
4. Product_Master – Product details
5. Region_Master – Regional targets
6. Calculations – KPI formulas
7. Pivot_Analysis – Regional and monthly analysis
8. MIS_Report – Management summary

## Key Performance Indicators

- Total Revenue
- Total Profit
- Profit Margin
- Completed Orders
- Units Sold
- Average Order Value

## Business Calculations

**Revenue**

`=Quantity*Unit_Price`

**Profit**

`=Revenue-Total_Cost`

**Profit Margin**

`=IFERROR(Profit/Revenue,0)`

## Business Rules

- Only completed orders are included in recognized sales revenue.
- Pending and cancelled orders are excluded from completed sales KPIs.
- Profit is calculated as revenue minus total cost.

## Dataset Information

The dataset contains 800 synthetic sales transactions across five regions:

North, South, East, West and Central.

It includes transaction dates, employees, products, categories, quantities, prices, costs, revenue, profit, targets, payment methods and order statuses.

## Future Enhancements

- Interactive
