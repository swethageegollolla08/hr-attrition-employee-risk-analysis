# HR Attrition and Employee Risk Analysis

## 1. Project Overview

This project analyzes employee data to understand attrition patterns and identify employee segments with higher attrition rates.

Using SQL and Excel, the analysis explores how factors such as overtime, age, department, salary, and other employee characteristics relate to employee attrition.

## 2. Problem Statement

Employee attrition can create challenges for organizations, including recruitment costs, loss of experienced employees, and workforce instability.

The objective of this project is to analyze employee data and answer the following business questions:

- What is the overall employee attrition rate?
- Which departments have higher attrition rates?
- Does overtime relate to higher employee attrition?
- Which age groups show higher attrition?
- Does salary level show differences in attrition?
- Can a rule-based risk score help identify employee segments requiring attention?

## 3. Business Objectives

- Measure the overall employee attrition rate.
- Identify departments with higher attrition.
- Analyze attrition patterns across age groups and salary levels.
- Compare attrition between employees working overtime and those not working overtime.
- Develop a rule-based employee risk score using selected factors.
- Present findings through an Excel dashboard.

## 4. Dataset

- **Dataset:** IBM HR Analytics Employee Attrition
- **Records:** 1,470 employees
- **Attributes:** 35
- **Target Column:** Attrition
- **Tools:** SQL, Microsoft Excel

## 5. Analysis Approach

**Step 1: Data Preparation – Excel**

- Reviewed employee records and column consistency.
- Checked the dataset before performing analysis.
- Prepared the data for analysis and dashboard development.

**Step 2: Data Analysis – SQL**

- Used GROUP BY and aggregate functions to calculate attrition rates.
- Applied CASE WHEN for conditional analysis.
- Used subqueries and ranking techniques to compare employee segments.
- Analyzed attrition across departments, age groups, overtime, and salary levels.
- Created a rule-based employee risk score using selected employee attributes.

**Step 3: Dashboard Development – Excel**

- Created KPI summaries to highlight total employees and attrition.
- Developed charts to compare attrition across departments and employee groups.
- Used PivotTables, PivotCharts, and interactive filters where applicable.
- Applied conditional formatting to highlight employee risk levels.

## 6. Key Findings

- **Overall Attrition:** 237 employees left the organization, representing approximately 16.12%.
- **Overtime:** Attrition was 30.53% among employees working overtime, compared with 10.44% among employees not working overtime.
- **Department:** Sales had an attrition rate of 20.63%, HR had 19.05%, and Research & Development had 13.84%.
- **Age Group:** Employees aged 18–25 showed an attrition rate of 35.77%.
- **Salary:** Employees in the lowest salary group showed an attrition rate of 28.61%.

These findings highlight differences in attrition across employee segments. They indicate areas for further investigation rather than proving that any individual factor caused employees to leave.

## 7. Employee Risk Analysis

A rule-based employee risk scoring approach was developed using selected factors such as overtime, salary level, and age.

- Assigned scores based on selected employee conditions.
- Combined individual scores to calculate an overall risk score.
- Grouped employees into risk categories.
- Used conditional formatting to highlight different risk levels.

**Note:** This is a rule-based scoring method, not a machine learning prediction model.

## 8. Business Recommendations

- Review workload and overtime practices to understand employee retention challenges.
- Investigate departments with relatively higher attrition rates.
- Explore retention and career-development opportunities for younger employees.
- Review compensation and employee engagement across salary groups.
- Monitor employee risk indicators to support workforce planning.

## 9. Dashboard

The Excel dashboard summarizes employee attrition patterns across departments, age groups, overtime, and salary levels.

## 10. Skills Demonstrated

- Data Analysis
- SQL Querying and Aggregation
- Excel Data Analysis
- PivotTables and PivotCharts
- Employee Attrition Analysis
- Rule-Based Risk Scoring
- Conditional Formatting
- Data Visualization
- Business Insight Generation
