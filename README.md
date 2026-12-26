# Customer Churn Analysis: Python, MySQL and Power BI

An end-to-end analysis of subscription churn for a fitness app: who leaves, when, why, and which early signals can be used to catch at-risk customers.

**Tools:** Python (pandas) · MySQL · Power BI (DAX)

---

## Business problem

42% of customers in this dataset have cancelled their subscription. The goal of this project is to answer four questions for a retention team:

1. Which customer segments (plan, channel, age, device) churn the most?
2. Why do customers say they leave?
3. Does low usage predict churn, and how early can it be detected?
4. What actions would reduce churn?

---

## Dataset

Two tables, joined on `customer_id`:

| Table | Rows | Description |
|---|---|---|
| `subscriptions` | 4,200 | One row per customer: signup date, plan type (monthly/annual), plan tier, price, acquisition channel, device, age group, churn flag, churn date, cancellation reason |
| `usage` | 30,525 (after cleaning) | One row per customer per month: workouts completed, minutes active, classes booked, support tickets |

Coverage: July 2024 to December 2025.

---

## Workflow

1. **Data cleaning (Python):** profiled both files, fixed quality issues and validated the result.
2. **Load (MySQL):** loaded the cleaned tables into MySQL.
3. **Modelling and visualisation (Power BI):** connected the tables with a one-to-many relationship on `customer_id`, built DAX measures and calculated columns, and designed a two-page dashboard.

### Data cleaning summary

| Issue found | Action |
|---|---|
| 160 exact duplicate rows in `usage` | Removed (30,685 → 30,525 rows) |
| `plan_tier` had inconsistent casing (6 values instead of 3) | Standardised to `basic`, `plus`, `premium` |
| 382 churned customers had no `cancel_reason` | Labelled `unknown` (kept, not dropped). Non-churned customers left as `NULL` by design |
| `signup_date` and `churn_date` stored as text | Converted to proper dates |
| `churned` stored as `yes`/`no` | Converted to 1/0 for easy aggregation (`AVG(churned)` = churn rate) |
| 503 missing `minutes_active` values | Kept as `NULL` and excluded from minutes-based metrics, because 448 of these rows have completed workouts, so zero would be false data |

**Validation checks:** no duplicate `(customer_id, month)` pairs, no orphan usage rows, no churn before signup, churn flag consistent with churn date, and row counts matched after the MySQL load.

---

## Dashboard

### Page 1: Overview
![Overview](docs/overview.png)

### Page 2: Who churns and why
![Who churns and why](docs/who_churns_and_why.png)

---

## Key findings

**Overview**
- **42.1% of customers have churned** (1,768 of 4,200).
- **Plan type is the biggest driver:** monthly plans churn at **51.2%** against **26.4%** for annual plans.
- **Plan tier makes little difference:** churn is between 41.5% and 43.4% across basic, plus and premium.
- **Churn volume has grown over time**, partly because the customer base has grown (December 2025: 159 churned customers against 54 in December 2024).

**Who churns and why**
- **Early engagement is the clearest warning sign.** Customers with 2 or fewer workouts a month in their first 2 months churn at **48.8%**, against **22.5%** for those with more than 5 (about 2.2x).
- **Acquisition channel matters.** Promo-offer customers churn at **50.8%**, about 1.5x the rate of referrals (33.8%).
- **Most cancellations come from lack of use.** "Not using enough" accounts for 32% of churners, price for 18%, and technical issues for 9%. Another 22% gave no reason.
- **The usage gap starts early.** Churned customers average about 3 workouts a month even 6 months before leaving, against 5.2 for retained customers. About 43% of churners leave within 90 days of signing up, and the median tenure at churn is 114 days.

---

## Recommendations

1. **Trigger an onboarding nudge** for anyone below 2 workouts a month by the end of their second month.
2. **Review promo-led acquisition.** Discounted signups churn most, so test whether better onboarding or a smaller discount improves retention.
3. **Encourage monthly-to-annual upgrades.** Annual customers churn at half the rate of monthly ones. An A/B test of an upgrade offer would show whether the effect is causal.
4. **Investigate the "not using enough" group** with re-engagement campaigns (class reminders, workout plans), since this is the largest named reason.

---

## DAX examples

```dax
Churn Rate % =
DIVIDE(
    CALCULATE(DISTINCTCOUNT(subscriptions[customer_id]), subscriptions[churned] = 1),
    DISTINCTCOUNT(subscriptions[customer_id])
)
```

```dax
Engagement Band =
IF(
    ISBLANK(subscriptions[Early Avg Workouts])
        || (subscriptions[churned] = 1 && subscriptions[Tenure Months] < 2),
    BLANK(),
    SWITCH(
        TRUE(),
        subscriptions[Early Avg Workouts] <= 2, "Low (2 or fewer)",
        subscriptions[Early Avg Workouts] <= 5, "Medium (2-5)",
        "High (more than 5)"
    )
)
```

Engagement is measured over each customer's **first two months** only, and customers who left within that window are excluded. This avoids circular reasoning, where churners look disengaged simply because they were observed for fewer months.

---

## Limitations

- This is an observational analysis. Low usage is associated with churn but is not proven to cause it.
- Recent signups have had less time to churn, so late-2025 cohorts can look better than they are.
- 22% of churned customers gave no cancellation reason, so reason percentages are indicative.
- `minutes_active` has missing values, so workouts are used as the main engagement measure.
- The dataset covers 18 months, so seasonality can't be assessed reliably.

---

## Repository structure

```
├── README.md
├── notebooks/
│   └── customer_churn.ipynb       # cleaning and validation
├── sql/
│   └── create_tables.sql          # table definitions and load steps
├── data/
│   ├── subscriptions.csv
│   └── usage.csv
├── powerbi/
│   └── churn_dashboard.pbix
└── docs/
    ├── overview.png
    └── who_churns_and_why.png
```

---

## How to reproduce

1. Run `notebooks/customer_churn.ipynb` to clean the raw CSVs.
2. Create the tables in MySQL with `sql/create_tables.sql` and load the cleaned data.
3. Open `powerbi/churn_dashboard.pbix`, update the MySQL connection and refresh.

---

## Author

**Vishwas**
Bengaluru, India
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
