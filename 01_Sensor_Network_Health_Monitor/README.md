# Sensor Network Health Assessment — Texas, 2021

## Summary

This project analyzes CO sensor readings to assess the overall health and reliability of a monitoring network.

## Business Case

The scenario is fictional, but the data is real.

You are a Data Associate on a team responsible for analyzing data from a third-party environmental sensor network. The client has raised concerns about missing data and unusual readings in their reports.

Your manager asks you to conduct a network health assessment to determine which sensors are reliable, which ones are experiencing issues, and which ones should be excluded before delivering the data to the client.

## Business Questions

- What is the completeness rate (percentage of expected readings received) for each sensor during the analyzed period?
- When do the longest data gaps occur, and how long do they last?
- Are there any duplicate records or inconsistent readings?
- Which readings are outliers or physically impossible?
- Which sensors would you recommend approving, monitoring, or excluding?

## Data

**Dataset:** `bigquery-public-data.epa_historical_air_quality`

**Table:** `bigquery-public-data.epa_historical_air_quality.co_hourly_summary`

## Methodology

- Extracted data corresponding exclusively to Texas and the year 2021.
- Created a calendar table containing 24 hourly timestamps per day, covering the entire year (8,760 expected hours).
- Calculated data completeness for each monitor on a daily, monthly, and annual basis by comparing received measurements against expected measurements.
- Established a minimum completeness threshold for acceptance and performed a sensitivity analysis using thresholds 5 percentage points above and below the baseline.
- Defined the following criteria to classify each monitor:

| Category | Criteria |
| --- | --- |
| Approved | Annual completeness ≥ 90% and no more than 3 months below the threshold |
| Monitored | Annual completeness < 90% and no more than 3 months below the threshold or Annual completeness >= 90% and more than 3 months below the threshold |
| Excluded | Annual completeness < 90% and more than 3 months below the threshold |

- Designed the measures required to implement the calculations and KPIs in DAX.

## How to Reproduce the Analysis

### 1. BigQuery — Schema Exploration

All queries were developed in BigQuery.

Start by executing the queries in `01_schema_check.sql`.

These queries identify the available tables in the dataset, their column names, and corresponding data types (INTEGER, FLOAT, STRING, etc.).

The final queries provide additional information about the dataset schema, helping establish which tables and fields are relevant to the analysis.

### 2. BigQuery — Data Extraction and Analysis

The `02_extract_readings.sql` file contains the queries used throughout the project.

For example, you will create a separate table in your own BigQuery project containing data filtered by a specific state (Texas by default) and time range (January 1, 2021 – December 31, 2021 by default). You will get a dataset named `Texas_CO_2021` with the queries of the 02_extract_readings.sql file.

In addition to the main dataset, the queries generate supporting tables containing information about data gaps, missing periods, and completeness rates.

Once the required tables and query results are available, you can export them as CSV files using either the BigQuery interface or the command-line interface (CLI).

### 3. Excel — Sensor Network Assessment

The sensor measurements and calculated completeness metrics are available in:

`EXCEL/01_sensor_network_health.xlsx`

The workbook contains three main worksheets with records organized by:

- Daily completeness.
- Monthly completeness.
- Annual completeness.

It also includes a dedicated monitor classification sheet, adjustable completeness thresholds, and charts to visualize the months with incomplete records.

### 4. Power BI — Interactive Dashboard

The interactive dashboard is available in:

`POWER BI/01_Sensor_network_health.pbix`

The dashboard contains two tables used to filter and analyze monitor-level KPIs.

![Power BI dashboard](/01_Sensor_Network_Health_Monitor/Images/dashboard.png)

Users can explore the information by month, year, individual monitor, and county.

## Decisions and Assumptions

- Only records from Texas during 2021 were considered.
- Completeness was determined exclusively by the presence of a reported measurement. Readings outside the expected range were reported as findings but still counted as valid records.
- The statistical assessment focused exclusively on data completeness, not on the actual air quality measurements reported by the monitors.

## Lessons Learned

### Research and Project Definition

One of the most important lessons was learning how to structure an investigation, select the appropriate tools, and define what information could be obtained from the available dataset.

Previously, I would have focused primarily on basic statistical indicators such as minimum, maximum, and average values, without paying as much attention to data gaps and completeness.

This project helped me understand that data quality assessment requires more than examining the values themselves. It is equally important to understand whether the data is consistently available and whether the underlying monitoring system is reliable.

### SQL and Data Quality Analysis

My SQL skills were significantly challenged during this stage.

Although I understood what I needed to accomplish, I initially struggled to connect information across multiple queries.

The analysis evolved from simply counting records and organizing them by day, month, and year to identifying missing periods between measurements, both hourly and daily.

As I progressed and became more familiar with the data types, I learned how to apply the appropriate commands for date transformations, manipulate window functions such as `LAG` and `LEAD`, and use ranking functions to highlight relevant records in specific queries.

Another important lesson was learning how to use `COALESCE` to handle NULL values when they needed to be treated as another data type for visualization and comparison purposes.

### Excel and Power BI

In Excel, the results were organized into three levels of analysis: daily records, a monthly summary, and an annual summary containing recommendations, observations, and findings.

For Power BI, I researched how to implement specific functionalities, defined the necessary measures, analyzed different time periods, and developed an interactive dashboard capable of addressing several business questions.

Some of the questions the dashboard can answer include:

- **Which monitors fall below the annual completeness threshold?**  
  4 monitors.

- **Which months had the highest number of monitors below the completeness threshold?**  
  February, March, and May, with 4 monitors below the threshold in each month.

- **Which county has the highest number of missing readings in Texas?**  
  Webb County.

![Excel example](/01_Sensor_Network_Health_Monitor/Images/excel_example.png)

## Findings

### 1. Network Overview

The analysis identified 12 CO (carbon monoxide) monitors in Texas.

A total of **93,208 out of 105,120 expected readings** were received across the network during 2021, resulting in an overall completeness rate of **88.67%**.

### 2. Monitor-Level Results

| Monitor ID | Completeness | Classification | County |
| --- | ---: | --- | --- |
| 48 029 1069 1 | 94% | Approved | Bexar |
| 48 113 0069 3 | 92% | Approved | Dallas |
| 48 141 0037 2 | 86% | Monitored | El Paso |
| 48 141 0044 2 | 88% | Monitored | El Paso |
| 48 141 1021 1 | 94% | Approved | El Paso |
| 48 201 1035 1 | 86% | Excluded | Harris |
| 48 201 1039 2 | 95% | Approved | Harris |
| 48 201 1052 1 | 97% | Approved | Harris |
| 48 309 1037 1 | 95% | Approved | McLennan |
| 48 439 1053 1 | 97% | Approved | Tarrant |
| 48 453 1068 1 | 98% | Approved | Travis |
| 48 479 0016 1 | 41% | Excluded | Webb |

### 3. Overall Network Reliability

With the minimum acceptance threshold set at 90%, the network requires further review.

However, after excluding the two monitors with the highest levels of incompleteness:

- **Webb County (48 479 0016 1):** 41% annual completeness and 10 months below the threshold.
- **Harris County (48 201 1035 1):** 86% annual completeness and 5 months below the threshold.

The remaining network achieved **82,064 out of 87,600 expected measurements**, equivalent to approximately **93.7% completeness**.

![10 of 12 monitors](Images/10_of_12_monitors.png)

### 4. Monitors Requiring Further Attention

Two additional monitors, 48 141 0037 2 and 48 141 0044 2, require further investigation.

Both fall below the annual completeness threshold but do not exceed three months below the monthly threshold.

- **Monitor 48 141 0037 2:** Stops reporting from November 16 onward.
- **Monitor 48 141 0044 2:** Experiences its main period of reduced reporting during May and June.

### 5. Data Quality Issues

- No duplicate records were identified through the SQL queries.
- A total of 43 negative readings were detected in monitor 48 201 1035 1 between March 1 and March 14. These readings were counted as received readings; completeness measures presence, not validity. Negative CO values were not validated against instrument range.

### 6. Sensitivity Analysis

The sensitivity analysis evaluated how changes in the minimum acceptance threshold affected monitor classification.

Comparing the 85% and 95% thresholds, 6 of 12 monitors change category (listed below), so the classification is sensitive to the threshold choice:

| Monitor code | Cat. 85% | Cat. 95% |
| --- | --- | --- |
| 48 029 1069 1 | Approved | Monitored |
| 48 113 0069 3 | Approved | Monitored |
| 48 141 0037 2 | Approved | Excluded |
| 48 141 0044 2 | Approved | Excluded |
| 48 141 1021 1 | Approved | Monitored |
| 48 201 1035 1 | Approved | Excluded |

There is only one monitor without months below the 95% threshold:

- 48 453 1068 1

The biggest gaps detected were:

| monitor_code | gap_start | gap_end | days |
| --- | --- | --- | --- |
| 48 479 0016 1 | 2021-07-24 | 2021-12-31 | 161 |
| 48 141 0037 2 | 2021-11-17 | 2021-12-31 | 45 |

### 7. Uri

Special attention was given to February due to Winter Storm Uri.

Network completeness dropped from 96% on February 14 to 53% on February 16 and stayed below the 90% threshold until February 23. The hypothesis points to Winter Storm Uri as a possible cause, although the available data does not independently verify this relationship.

## Recommendations

For 2021 exclude Webb and 1035 from the network health analysis, for other analysis the records must be validated accordingly with the objective of the research.

Monitors 0037 and 0044 may be verified before actual measurements analysis.

A more detailed statistical analysis is recommended if the objective is to evaluate the CO conditions measured by the monitors.

This project was limited to assessing network health and data completeness rather than interpreting the reported measurement values.

It is also recommended to compare monitor performance across multiple years to identify potential replacements and evaluate how up to date the monitoring network is.

This recommendation is partially motivated by the presence of monitors reporting different measurement detection limits (MDL), suggesting that some sensors may have different measurement sensitivities.

![February completeness](/01_Sensor_Network_Health_Monitor/Images/february.png)

## Limitations

- **Single sensor type:** Only carbon monoxide (CO) monitors were analyzed. Other sensor types could be included to determine whether different monitoring networks experienced similar failures during the same periods and whether correlations exist.
- **Single-year analysis:** Only 2021 was considered. Consequently, monitors installed after the beginning of the selected period or decommissioned before its end may not be adequately represented.
- **Limited measurement validation:** The analysis verified the presence and completeness of records but did not validate whether reported measurements fell within the expected operating ranges.
- **Arbitrary acceptance threshold:** The 90% completeness threshold and the maximum of three months below the threshold were methodological assumptions used to classify monitors as approved, monitored, or excluded.
- **Unidentified causes of missing data:** The underlying causes of incomplete measurements were not investigated. Further research would be necessary to determine whether gaps resulted from equipment failures, maintenance, communication issues, environmental conditions, or other factors.
