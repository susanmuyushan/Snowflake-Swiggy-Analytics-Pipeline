# Snowflake-Swiggy-Analytics-Pipeline
An end-to-end Snowflake data engineering project for food delivery analytics, featuring CSV ingestion, incremental ELT, SCD Type 2, dimensional modeling, and business KPI reporting.

## Project Overview

This project demonstrates an end-to-end data engineering
pipeline using Snowflake for food delivery and order analytics.

The project transforms raw CSV data into an analytics-ready
data warehouse through a layered architecture, incremental
data processing, dimensional modeling, and business KPI views.

## Technologies

- Snowflake
- Snowflake SQL
- CSV
- Snowflake Internal Stages
- Snowflake Streams
- Change Data Capture (CDC)
- SQL MERGE
- Slowly Changing Dimensions (SCD Type 2)
- Dimensional Modeling
- ELT

## Data Architecture

The project follows a three-layer data warehouse architecture.

```mermaid
flowchart TD
    A[Source CSV Files] --> B[Snowflake Internal Stage]
    B --> C[Staging Layer]
    C --> D[Clean Layer]
    D --> E[Consumption Layer]
    E --> F[Dimension Tables]
    E --> G[Order Item Fact Table]
    F --> H[KPI Views]
    G --> H
    H --> I[Business Analytics]
```

### 1. Staging Layer

- Ingest source CSV files into Snowflake internal stages.
- Define file formats for structured data ingestion.
- Load source data into staging tables using COPY INTO.
- Preserve source records for downstream processing.

### 2. Clean Layer

- Transform staging data into structured business entities.
- Standardize data types and handle data quality issues.
- Use Snowflake Streams to capture incremental changes.
- Apply SQL MERGE statements for incremental processing.

### 3. Consumption Layer

- Build a dimensional data warehouse using a star schema.
- Create fact and dimension tables.
- Apply SCD Type 2 to selected dimensions for historical
  change tracking.
- Prepare analytics-ready datasets for business reporting.

## Dimensional Data Model

### Dimension Tables

| Dimension | Description |
|---|---|
| Restaurant Location | Restaurant location information |
| Restaurant | Restaurant attributes |
| Customer | Customer information |
| Customer Address | Customer address information |
| Menu | Food items and menu attributes |
| Delivery Agent | Delivery agent information |
| Date | Calendar and date attributes |

### Fact Table

**Order Item Fact**

The central fact table represents order-item-level
transactions and supports food delivery analytics.

It connects transactional records with the relevant
dimension tables for analytical queries and reporting.

## Incremental Data Processing

The pipeline uses Snowflake Streams and SQL MERGE
to process incremental data changes.

Key concepts include:

- Change Data Capture (CDC)
- Incremental Data Loading
- Insert and Update Operations
- Historical Data Tracking
- Slowly Changing Dimensions
- Surrogate and Hash Keys

## Business KPIs

The consumption layer provides SQL views to support
business performance analysis, including:

- Total Revenue
- Total Orders
- Average Revenue per Order
- Average Revenue per Item
- Daily Revenue Trends
- Monthly Revenue Trends

## Repository Structure

```text
Snowflake-Swiggy-Analytics-Pipeline/
│
├── Swiggy_Order_Data/
├── 01 Create DB + Schema.sql
├── 02 Location Entity.sql
├── 03 Restaurant Entity.sql
├── 04 Customer Entity.sql
├── 05 Customer Address Entity.sql
├── 06 Menu Entity.sql
├── 07 Delivery Agent.sql
├── 08 Delivery Entity (Tx).sql
├── 09 Orders Entity (Tx).sql
├── 10 Order Item Entity (Tx).sql
├── 11 Date Dim.sql
├── 12 Order Item Fact.sql
├── 13 KPI Views.sql
└── README.md
```

## Getting Started

1. Create a Snowflake database and required schemas.
2. Configure internal stages and CSV file formats.
3. Upload the source CSV files.
4. Execute the SQL scripts in sequential order.
5. Validate staging and clean-layer data.
6. Build and populate dimension tables.
7. Populate the order item fact table.
8. Create KPI views for business analytics.
9. Test incremental data processing.

## Key Data Engineering Skills

- Cloud Data Warehousing
- End-to-End ELT Pipeline Development
- SQL Development
- Data Ingestion and Transformation
- Change Data Capture
- Incremental Data Processing
- Slowly Changing Dimensions (SCD Type 2)
- Star Schema Design
- Fact and Dimension Modeling
- Business KPI Development

## Learning Objectives

- Understand layered data warehouse architecture.
- Build incremental ELT pipelines using Snowflake.
- Implement dimensional modeling for transactional data.
- Understand historical data tracking using SCD Type 2.
- Develop analytical SQL views for business reporting.

## Acknowledgements

This project is a hands-on learning implementation based on
the Swiggy data engineering tutorial by Data Engineering Simplified.

Original Resources:

- [YouTube Tutorial](https://www.youtube.com/watch?v=IktHL33Wgug)
- [Project Documentation](https://data-engineering-simplified.medium.com/swiggy-end-to-end-data-engineering-project-3f1af55005bf)

## Author

Yushan Mu
