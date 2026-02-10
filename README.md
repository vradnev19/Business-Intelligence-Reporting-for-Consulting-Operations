📊 Business Intelligence Dashboard – Consulting Operations
📌 Project Overview

This project demonstrates the design and development of an end-to-end Business Intelligence solution using Power BI, focused on transforming operational data into clear, automated, and decision-supporting reports.

The dashboard simulates a consulting and technology services company that delivers projects in areas such as Data, Cloud, Digital, and Business Intelligence. The goal is to help management and consultants track revenue, profitability, and utilization through interactive BI reporting.

🎯 Business Goal

To provide a centralized BI dashboard that enables stakeholders to:

Monitor project financial performance

Track consultant workload and utilization

Analyze revenue trends over time

Understand client and project profitability

The report is designed for executive-level overview as well as operational analysis.

🗂 Data Sources

The dashboard integrates data from multiple structured sources:

1️⃣ Projects

Contains information about client projects:

Project type (BI, Cloud, Data, Digital)

Budget

Timeline

Status (Active / Completed)

2️⃣ Consultants

Contains employee data:

Role and seniority

Department

Hourly rate

3️⃣ Time Tracking (Fact Table)

Operational data linking consultants to projects:

Hours worked per day

Project assignment

Consultant assignment

🧠 Data Modeling

A star schema model was implemented:

Fact Table: Time Tracking

Dimension Tables: Projects, Consultants, Date

Key modeling steps:

Relationships defined between fact and dimension tables

A dedicated Date table created using DAX

Data structured to support scalable and reusable BI reporting

This ensures accurate aggregations and supports time-based analysis.

🧮 Key DAX Measures

The following measures were created to support business insights:

Total Hours Worked

Total Revenue (based on hours × consultant rate)

Project Cost

Profit (Budget − Cost)

Average Utilization

These measures transform raw operational data into business KPIs.

📊 Dashboard Pages
🟦 Executive Overview

High-level KPIs and trends for decision-makers:

Total Revenue

Total Hours Worked

Total Profit

Average Utilization

Revenue by Project Type

Revenue Trend Over Time

Interactive filters by Client and Project Status

🟩 Project Performance

Detailed project-level financial insights:

Budget vs. Cost vs. Profit

Profitability comparison

Filtering by client and project status

🟧 Consultant Utilization

Workforce performance analysis:

Hours worked per consultant

Utilization rate

Department workload distribution

🟪 Client Insights

Client-focused performance view:

Revenue by client

Profitability by client

Project distribution

⚙️ BI Features Demonstrated

This project showcases key Business Intelligence competencies:

✔ Connecting multiple data sources
✔ Data modeling using a star schema
✔ Writing business-driven DAX measures
✔ Designing interactive and user-friendly dashboards
✔ Building management-level KPI reporting
✔ Enabling report filtering and self-service analysis

🚀 Tools Used

Power BI Desktop

DAX (Data Analysis Expressions)

Data modeling and visualization best practices

👨‍💼 Author

Vasil Radnev
Junior Business Intelligence / Business Analyst

📍 Sofia, Bulgaria
🔗 GitHub: github.com/vradnev19

📢 Notes

This is a portfolio project created to demonstrate practical BI and data analysis skills in a consulting-style business scenario.
