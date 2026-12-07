<div align = center>

# Data Bank

</div>

## Table of Contents
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)

## Problem Statement

Danny launched a new digital banking initiative, the Data Bank, which combines traditional banking services with cloud data storage. Unlike other digital banks, Data Bank allocates cloud storage limits based on how much a customer has in their account. The management team at Data Bank needs to analyze customer banking and transaction data to understand customer growth, account balances, and cloud storage requirements. 

## Dataset 

The Data Bank team has prepared the data model for this case study as well as a few example rows for the complete dataset.

The database has three tables, `regions`, `customer_nodes`, and `customer_transactions`. Their relationship is illustrated in the following ER diagram:

```mermaid
erDiagram
    regions{
        INTEGER region_id
        VARCHAR region_name
    }
    customer_nodes{
        INTEGER customer_id
        INTEGER region_id
        INTEGER node_id
        DATE start_date
        DATE end_date
    }
    customer_transactions{
        INTEGER customer_id
        DATE txn_date
        VARCHAR txn_type
        INTEGER txn_amount
    }
    regions ||--|{ customer_nodes : ""
    customer_nodes ||--|{customer_transactions: ""
```

### Regions Table
This table contains the `region_id` and their respective `region_name` values.

<div align = center>

| region_id | region_name |
| :---: | --- |
| 1 | Africa |
| 2 | America |
| 3 | Asia |
| 4 | Europe |
| 5 | Oceania |

</div>

### Customer Nodes Table

Customers are randomly distributed across the nodes according to their region, specifying exactly which node contains both their cash and data. This table tracks the movement of customers across different nodes within their respective regions.

<div align = center>

| customer_id | region_id | node_id | start_date | end_date   |
| :---------: | :-------: | :-----: | :--------- | :--------- |
| 1           | 3         | 4       | 2020-01-02 | 2020-01-03 |
| 2           | 3         | 5       | 2020-01-03 | 2020-01-17 |
| 3           | 5         | 4       | 2020-01-27 | 2020-02-18 |
| 4           | 5         | 4       | 2020-01-07 | 2020-01-19 |
| 5           | 3         | 3       | 2020-01-15 | 2020-01-23 |
| 6           | 1         | 1       | 2020-01-11 | 2020-02-06 |
| 7           | 2         | 5       | 2020-01-20 | 2020-02-04 |
| 8           | 1         | 2       | 2020-01-15 | 2020-01-28 |
| 9           | 4         | 5       | 2020-01-21 | 2020-01-25 |
| 10          | 3         | 4       | 2020-01-13 | 2020-01-14 |

</div>

### Customer Transactions Table

This table stores transaction details for customer deposits, withdrawals, and purchases made using the debit card.

<div align = center>

| customer_id | txn_date   | txn_type | txn_amount |
| :---------: | :--------- | :------- | :--------- |
| 429         | 2020-01-21 | deposit  | 82         |
| 155         | 2020-01-10 | deposit  | 712        |
| 398         | 2020-01-01 | deposit  | 196        |
| 255         | 2020-01-14 | deposit  | 563        |
| 185         | 2020-01-29 | deposit  | 626        |
| 309         | 2020-01-13 | deposit  | 995        |
| 312         | 2020-01-20 | deposit  | 485        |
| 376         | 2020-01-03 | deposit  | 706        |
| 188         | 2020-01-13 | deposit  | 601        |
| 138         | 2020-01-11 | deposit  | 520        |
</div>

## Case Study

### A. Customer Nodes Exploration

#### 1. How many unique nodes are there on the Data Bank system?
```
SELECT
	COUNT(DISTINCT node_id) AS node_count
FROM customer_nodes
```
> Used COUNT(DISTINCT) to find the number of unique nodes from customer_nodes table

| node_count |
| --- |
| 5 |

#### 2. What is the number of nodes per region?
```
SELECT
	region_name,
	COUNT(DISTINCT node_id) AS node_count
FROM customer_nodes AS cn
JOIN regions AS r
	ON cn.region_id = r.region_id
GROUP BY region_name
```

| region_name | node_count |
| :---------- | :--------- |
| Africa      | 5          |
| America     | 5          |
| Asia        | 5          |
| Australia   | 5          |
| Europe      | 5          |

#### 3. How many customers are allocated to each region?
```
SELECT
	region_name,
	COUNT(DISTINCT customer_id) AS customer_count
FROM customer_nodes AS cn
JOIN regions AS r
	ON cn.region_id = r.region_id
GROUP BY region_name
```

| region_name | node_count |
| :---------- | :--------- |
| Africa      | 102        |
| America     | 105        |
| Asia        | 95         |
| Australia   | 110        |
| Europe      | 88         |


#### 4. How many days on average are customers reallocated to a different node?
```
SELECT DISTINCT end_date
FROM customer_nodes
ORDER BY end_date DESC
-- problematic date found '9999-12-31'; exclude from calculation

SELECT 
	AVG(DATEDIFF(DAY, start_date, end_date)) AS avg_number_of_day
FROM customer_nodes
WHERE end_date != '9999-12-31'
```


#### 5. What is the median, 80th and 95th percentile for this same reallocation days metric for each region?
```
WITH reallocation_days_cte AS (
SELECT 
	customer_id,
	cn.region_id,
	region_name,
	DATEDIFF(DAY, start_date, end_date) AS reallocation_days
FROM customer_nodes AS cn
JOIN regions r
	ON cn.region_id = r.region_id
WHERE end_date != '9999-12-31'
)
SELECT DISTINCT
	region_name,
	PERCENTILE_CONT(0.5) WITHIN GROUP(ORDER BY reallocation_days) OVER(PARTITION BY region_name) AS median,
	PERCENTILE_CONT(0.8) WITHIN GROUP(ORDER BY reallocation_days) OVER(PARTITION BY region_name) AS percentile_80,
	PERCENTILE_CONT(0.95) WITHIN GROUP(ORDER BY reallocation_days) OVER(PARTITION BY region_name) AS percentile_95
FROM reallocation_days_cte
```
| region_name | median | percentile_80 | percentile_95 |
| :---------- | :----- | :------------ | :------------ |
| Australia   | 15     | 23            | 28            |
| Africa      | 15     | 24            | 28            |
| Asia        | 15     | 23            | 28            |
| America     | 15     | 23            | 28            |
| Europe      | 15     | 24            | 28            |



---

### B. Customer Transactions

#### 1. What is the unique count and total amount for each transaction type?
```
SELECT
	txn_type,
	COUNT(txn_id) AS unique_cnt,
	SUM(txn_amount) AS total_amt
FROM 
customer_transactions
GROUP BY txn_type
```

| txn_type   | unique_cnt | total_amt |
| :--------- | :--------- | :-------- |
| withdrawal | 1580       | 793003    |
| deposit    | 2671       | 1359168   |
| purchase   | 1617       | 806537    |

#### 2. What is the average total historical deposit counts and amounts for all customers?
```
WITH deposits_cte AS (
	SELECT
		customer_id,
		COUNT(txn_type)*1.0 AS deposit_cnt,
		SUM(txn_amount)*1.0 AS deposit_sum
	FROM customer_transactions
	WHERE txn_type = 'deposit'
	GROUP BY customer_id
)
SELECT
	AVG(deposit_cnt) AS avg_deposit_cnt,
	AVG(deposit_sum) AS avg_deposit_sum
FROM deposits_cte
```

| avg_deposit_cnt | avg_deposit_sum |
| ---- | ----|
| 5.342 | 2718.336|

#### 3. For each month - how many Data Bank customers make more than 1 deposit and either 1 purchase or 1 withdrawal in a single month?

```
WITH transaction_cnt_cte AS(
	SELECT
		DATETRUNC(month, txn_date) AS month_trunc,
		DATENAME(month, txn_date) AS month,
		customer_id,
		SUM(CASE WHEN txn_type = 'deposit' THEN 1 END) AS deposit_cnt,
		SUM(CASE WHEN txn_type = 'withdrawal' THEN 1 END) AS withdrawal_cnt,
		SUM(CASE WHEN txn_type = 'purchase' THEN 1 END) AS purchase_cnt
	FROM customer_transactions
	GROUP BY 
		DATETRUNC(month, txn_date), 
		DATENAME(month, txn_date),
		customer_id
)
SELECT 
	month,
	COUNT(customer_id) AS customer_count
FROM transaction_cnt_cte
WHERE deposit_cnt >1 AND (purchase_cnt = 1 OR withdrawal_cnt = 1)
GROUP BY month_trunc, month
ORDER BY month_trunc
```
| month | count |
| --- | --- |
| January | 115 |
| February | 108 |
| March | 113 | 
| April | 50 |

#### 4. What is the closing balance for each customer at the end of the month?
```
WITH monthly_txn_cte AS(
	SELECT customer_id,
	       DATETRUNC(month, txn_date) AS month_trunc,
		   DATENAME(month, txn_date) AS month_name,
	       SUM(
			CASE WHEN txn_type = 'deposit' THEN txn_amount
			ELSE -txn_amount END
			) AS txn_total
	FROM customer_transactions
	GROUP BY customer_id,  
		DATETRUNC(month, txn_date), DATENAME(month, txn_date)
)SELECT customer_id,
	       month_name,
	       COALESCE(SUM(txn_total) OVER(
			PARTITION BY customer_id 
			ORDER BY month_trunc 
			ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 
			0) AS closing_balance
	FROM monthly_txn_cte
```

| customer_id | month    | closing_balance |
| :---------- | :------- | :-------------- |
| 1           | January  | 312             |
| 1           | March    | -640            |
| 2           | January  | 549             |
| 2           | March    | 610             |
| ... | ... | ... |
| 499 | January  | -304 |
| 499 | February | 1415 |
| 499 | March    | 599  |
| 500 | January  | 1594 |
| 500 | February | 2981 |
| 500 | March    | 2251 |

#### 5. What is the percentage of customers who increase their closing balance by more than 5%?

```

WITH monthly_txn_cte AS(
	SELECT customer_id,
	       DATETRUNC(month, txn_date) AS month_trunc,
		   DATENAME(month, txn_date) AS month_name,
	       SUM(
			CASE WHEN txn_type = 'deposit' THEN txn_amount
			ELSE -txn_amount END
			) AS txn_total
	FROM customer_transactions
	GROUP BY customer_id,  
		DATETRUNC(month, txn_date), DATENAME(month, txn_date)
), closing_bal_cte AS (
	SELECT customer_id,
		month_name,
	    month_trunc,
	    COALESCE(SUM(txn_total) OVER(
		PARTITION BY customer_id 
		ORDER BY month_trunc 
		ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 
		0) AS closing_balance
	FROM monthly_txn_cte

), changes_cte AS (
	SELECT 
		customer_id,
		month_name,
		ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY month_trunc DESC
        ) AS monthn,
		closing_balance,
		LAG(closing_balance) OVER(PARTITION BY customer_id
		ORDER BY month_trunc
		) AS prev_bal,
		(closing_balance - 
		LAG(closing_balance) OVER( PARTITION BY customer_id
		ORDER BY month_trunc
		))/ NULLIF(LAG(closing_balance) OVER(
		PARTITION BY customer_id
		ORDER BY month_trunc
		),0) *100 AS pct_change
	FROM closing_bal_cte
) SELECT 
	100.0*COUNT(DISTINCT customer_id) /(SELECT COUNT(DISTINCT customer_id) FROM customer_transactions) AS pct
	FROM changes_cte
```

| pct |
| --- |
| 19.20 |



---

### C. Data Allocation Challenge

To test out a few different hypotheses - the Data Bank team wants to run an experiment where different groups of customers would be allocated data using 3 different options:

- Option 1: data is allocated based off the amount of money at the end of the previous month
- Option 2: data is allocated on the average amount of money kept in the account in the previous 30 days
- Option 3: data is updated real-time
For this multi-part challenge question - you have been requested to generate the following data elements to help the Data Bank team estimate how much data will need to be provisioned for each option:

- running customer balance column that includes the impact each transaction
- customer balance at the end of each month
- minimum, average and maximum values of the running balance for each customer

Using all of the data available - how much data would have been required for each option on a monthly basis?


--- 


### Extra Challenge
Data Bank wants to try another option which is a bit more difficult to implement - they want to calculate data growth using an interest calculation, just like in a traditional savings account you might have with a bank.

If the annual interest rate is set at 6% and the Data Bank team wants to reward its customers by increasing their data allocation based off the interest calculated on a daily basis at the end of each day, how much data would be required for this option on a monthly basis?

Special notes:

Data Bank wants an initial calculation which does not allow for compounding interest, however they may also be interested in a daily compounding interest calculation so you can try to perform this calculation if you have the stamina!


### Presentation