# Financial Transaction Fraud Detection Pipeline

PySpark pipeline processing 6.3M+ financial transactions 
for fraud signal analysis and detection.

## Tech Stack
- PySpark 3.5.3
- Python 3.11
- Dataset: PaySim (Kaggle)

## Pipeline
1. Data ingestion and quality audit
2. Feature engineering
3. Fraud signal analysis
4. Window function behavioural detection
5. Parquet output partitioned by type

## Key Findings
- TRANSFER fraud rate is 4.2x higher than CASH_OUT
- Transactions above £1M have 16x the average fraud rate
- Complete account drainage catches most CASH_OUT fraud 
  but misses structured TRANSFER fraud
