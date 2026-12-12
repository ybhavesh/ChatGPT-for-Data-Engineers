# Chapter 9: Real-World Projects and Use Cases

This chapter combines the prompting, Python, SQL, and security habits from earlier chapters into four end-to-end data engineering projects: an S3-to-PostgreSQL ETL pipeline, automated data quality gates, automated PDF sales reporting, and API-driven engineering automations.

## Topics Covered
* Building a Full ETL Workflow with ChatGPT Assistance
* Automating Data Quality Checks
* Generating Reports and Insights from Raw Data
* ChatGPT + APIs: Automating Routine Engineering Tasks

## Prerequisites
* A ChatGPT account (web or API access)
* Python 3.11 or higher
* Python libraries: `pandas`, `boto3`, `sqlalchemy`, `psycopg2-binary`, `matplotlib`, `seaborn`, `requests`, `schedule`
* Access to a PostgreSQL database (local or cloud-hosted)
* *(Optional)* AWS S3 credentials, a Slack incoming webhook URL, and SMTP credentials configured via environment variables

## Files in This Folder
* `sales.csv` – Retail sales dataset (100 transactions, August 2023) used for the automated reporting and PDF generation project.
* Python scripts for the S3-to-PostgreSQL ETL job, data quality validation suite, PDF sales report generator, and Slack/email API automations.
