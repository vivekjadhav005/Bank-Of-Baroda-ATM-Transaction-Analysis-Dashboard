# 🏧 Bank Of Baroda ATM Transaction Analysis Dashboard

An interactive **Power BI dashboard** designed to analyze ATM transaction performance, cost, revenue, profitability, uptime, and transaction trends.

This project provides an interactive analytical view of ATM operations using Power BI, with multiple dashboard pages for high-level analysis as well as detailed ATM and transaction-level insights.

---

## 📊 Dashboard Preview

### 🏠 Home Page

![BOB ATM Dashboard Home](screenshots/home.png)

The Home page provides an introduction to the ATM Transaction Analysis dashboard with easy navigation to the main Dashboard and Details sections.

---

### 📈 Main Dashboard

![BOB ATM Transaction Dashboard](screenshots/dashboard.png)

The main dashboard provides a consolidated view of ATM performance, including:

* Total Cost
* Average Total Transactions
* Gross Profit %
* Average ATM Uptime
* Average EBILL
* ATM Revenue
* MHA Revenue
* Monthly Revenue
* Financial and Non-Financial Transactions
* Transaction trends by date
* ATM cost and maintenance analysis

---

### 🔍 Detailed Analysis

![BOB ATM Transaction Details](screenshots/details.png)

The Details page provides deeper analysis using range-based segmentation and performance indicators.

It includes:

* Margin Range Analysis
* Current Month Transaction Range
* Previous Month Transaction Range
* ATM ID Count
* Revenue Performance
* Rent
* Monthly Revenue
* Gross Profit %
* Average Uptime
* Average Total Transactions
* EBILL

---

## 🎯 Project Objectives

The main objectives of this dashboard are:

* Analyze ATM transaction performance.
* Understand ATM revenue and cost patterns.
* Monitor ATM uptime and operational performance.
* Compare financial and non-financial transactions.
* Analyze monthly and regional revenue trends.
* Identify profitable and underperforming ATM segments.
* Provide an interactive dashboard for business analysis and decision-making.

---

## 📌 Key Dashboard KPIs

The dashboard includes important Key Performance Indicators (KPIs):

| KPI                | Description                          |
| ------------------ | ------------------------------------ |
| **Total Cost**     | Overall ATM-related cost             |
| **AVG Total TXN**  | Average number of total transactions |
| **Gross Profit %** | Profitability percentage             |
| **Avg Up Time**    | Average ATM uptime                   |
| **Avg EBILL**      | Average electronic billing value     |

---

## 📈 Dashboard Analysis

### 1. Cost Analysis

The Cost Analysis section provides insights into ATM cost and maintenance-related information.

It includes visual analysis for:

* CRA
* ATM AMC
* Spare Replacement
* Site Maintenance
* UPS AMC
* ATM AMC
* VSAT AMC

---

### 2. Revenue Analysis

The dashboard compares different revenue metrics across regions/states.

The analysis includes:

* ATM Revenue
* MHA Revenue
* Monthly Revenue

Regional performance can be compared using interactive visualizations.

---

### 3. Transaction Analysis

The dashboard provides transaction-level trend analysis, including:

* Financial Transactions
* Non-Financial Transactions
* Monthly Transaction Trends
* Transaction Changes by Date

This helps in understanding transaction volume and identifying changes over time.

---

### 4. Range Analysis

The Details page contains range-based analysis for ATM performance.

The dashboard segments ATMs based on:

* Margin Range
* Current Month Transaction Range
* Previous Month Transaction Range

This allows different ATM performance groups to be analyzed separately.

---

### 5. ATM Performance Analysis

The detailed performance table provides information such as:

* Rent
* Monthly Revenue
* Gross Profit %
* Average Uptime
* Average Transactions
* EBILL

This makes it easier to compare ATM performance across different regions and performance ranges.

---

## 🛠️ Tools & Technologies

The project was developed using:

* **Microsoft Power BI**
* **Power Query**
* **DAX**
* **Microsoft Excel**

### Technology Workflow

```text
Excel Dataset
      ↓
Power Query
      ↓
Data Transformation & Cleaning
      ↓
Data Modeling
      ↓
DAX Measures
      ↓
Power BI Visualizations
      ↓
Interactive Dashboard
```

---

## 📂 Project Structure

```text
BOB-ATM-Transaction-Analysis/
│
├── README.md
│
├── BOB_ATM_Transaction_Analysis.pbix
│
├── BOB_Source.xlsx
│
└── screenshots/
    ├── home.png
    ├── dashboard.png
    └── details.png
```

---

## 📁 Project Files

| File                                | Description                      |
| ----------------------------------- | -------------------------------- |
| `BOB_ATM_Transaction_Analysis.pbix` | Power BI dashboard file          |
| `BOB_Source.xlsx`                   | Source dataset used for analysis |
| `screenshots/home.png`              | Dashboard home page screenshot   |
| `screenshots/dashboard.png`         | Main dashboard screenshot        |
| `screenshots/details.png`           | Detailed analysis screenshot     |
| `README.md`                         | Project documentation            |

---

## 🎨 Dashboard Features

### Interactive Navigation

The dashboard contains navigation buttons for:

* 🏠 Home
* 📊 Dashboard
* 🔍 Details

### Interactive Filters

Users can interact with the available month/range selections to explore different portions of the data.

### Visual Analytics

The dashboard uses multiple visualization types, including:

* KPI Cards
* Donut Charts
* Column Charts
* Bar Charts
* Waterfall Chart
* Tables
* Conditional Formatting

---

## 💡 Business Insights

This dashboard can help business users:

* Monitor ATM operational performance.
* Compare revenue across different regions.
* Analyze transaction volume.
* Understand ATM maintenance costs.
* Identify high-performing ATM segments.
* Monitor profitability.
* Evaluate ATM uptime.
* Compare current and previous month transaction ranges.

---

## 📊 Example Dashboard Metrics

The dashboard currently presents metrics such as:

```text
Total Cost        → 296M
AVG Total TXN     → 178.89
Gross Profit %    → 59.6%
Avg Up Time       → 91.9%
Avg EBILL         → 2.21K
```

> These values are displayed from the dashboard analysis and may change depending on the selected filters or dataset.

---

## 🚀 How to Use the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/BOB-ATM-Transaction-Analysis.git
```

### 2. Open the Project

Open:

```text
BOB_ATM_Transaction_Analysis.pbix
```

using **Microsoft Power BI Desktop**.

### 3. Dataset

The source Excel file is available in the repository:

```text
BOB_Source.xlsx
```

If Power BI asks for the source file location, update the Excel file path in Power Query.

### 4. Explore the Dashboard

Use the navigation buttons and available filters to explore:

* Home
* Dashboard
* Details

---

## 📌 Dashboard Pages

| Page             | Purpose                                            |
| ---------------- | -------------------------------------------------- |
| 🏠 **Home**      | Project introduction and navigation                |
| 📊 **Dashboard** | Overall ATM cost, revenue and transaction analysis |
| 🔍 **Details**   | Detailed range and ATM performance analysis        |

---

## 🌟 Project Highlights

* Interactive Power BI dashboard
* Professional dark-themed UI
* Multiple analytical pages
* KPI-based performance monitoring
* Revenue analysis
* Cost analysis
* Transaction trend analysis
* ATM performance segmentation
* Current vs previous month analysis
* Interactive filtering
* Business-oriented data visualization

---

## 📚 Learning Outcomes

Through this project, the following Power BI concepts were applied:

* Data Import
* Data Cleaning
* Power Query
* Data Transformation
* Data Modeling
* DAX Measures
* KPI Creation
* Data Visualization
* Interactive Filters
* Dashboard Navigation
* Business Data Analysis
