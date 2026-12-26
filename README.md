# Automated FP&A Variance & Value-Driver Analysis

> A Python-based FP&A pipeline for the monthly close review. It builds a multi-version P&L (Actual, Budget, Rolling Forecast v1–v3), quantifies Actual-vs-Budget variances, decomposes revenue variance into volume, price and discount drivers, flags abnormal and persistent movements, and presents the results in a dashboard notebook.

## Key Results

January–October 2026, Actual vs Budget (synthetic data):

| | Actual | Budget | Variance | Variance % |
|---|---:|---:|---:|---:|
| Revenue | 36.24M | 36.60M | −0.35M | −1.0% |
| Gross profit | 18.83M | 19.76M | −0.93M | −4.7% |
| EBITDA | 7.19M | 8.40M | −1.21M | **−14.4%** |

- **Cost, not revenue, drives the EBITDA miss.** Revenue is only 1% below budget. COGS is 577K over budget, of which 449K falls in Q2 2026.
- **The revenue shortfall is a volume problem.** Volume cost 539K, partly offset by discount (+149K) and price (+37K). Europe accounts for 338K of the volume loss.
- **Small misses can persist.** In October 2026, North America revenue was below budget for the sixth month in a row, although no single month was flagged as an anomaly.

**Net variance by region.** All accounts are summed, so this is the EBITDA variance.

![Monthly EBITDA variance by region, January 2024 to October 2026](docs/images/variance_trend_by_region.png)

**Revenue drivers, October 2026**

![Volume, price and discount effects on revenue in October 2026](docs/images/revenue_drivers.png)

## Business Problem

In most FP&A teams, the monthly variance review is manual: analysts export ledgers, rebuild the P&L in Excel, compare it to the budget line by line, and then spend most of the cycle explaining *why* the numbers moved. This is slow, error-prone, and the commentary is often inconsistent from month to month.

This project automates the calculations so the analyst's time goes into judgement, not reconciliation:

```
Financial variance  →  Materiality screen  →  Business driver  →  Anomaly / persistence  →  Management insight
```

## Scope

| Dimension | In scope |
|---|---|
| Scenarios | Actual, Budget, Rolling Forecast v1 / v2 / v3 |
| Time horizon | Monthly. Budget and forecasts: Jan 2024 – Dec 2026. Actuals: Jan 2024 – Oct 2026 (last closed month) |
| Forecast versions | Actuals through Mar (v1), Jun (v2) and Sep 2026 (v3), then budget for the remaining months |
| Organization | 4 regions (North America, Europe, APAC, Other) |
| Products | 4 products (Alpha, Beta, Gamma, Delta) |
| P&L lines | Revenue, COGS, Gross Profit, Payroll, Marketing, IT, Travel, OpEx, EBITDA |
| Revenue drivers | Volume, list price, discount |

Variance, driver and anomaly analysis covers Actual vs Budget. Forecast versions are built as P&Ls only. Customer count is generated but not analysed yet.

**Out of scope:** balance sheet and cash flow, FX translation, inter-company eliminations, headcount-level payroll planning.

## Data

All data is synthetic and produced by `code/generate.ipynb` with a fixed random seed (42). Four business scenarios are injected into the actuals, so the analytics have a known "ground truth" to detect:

| Scenario | Period | Effect |
|---|---|---|
| Alpha volume shortfall in Europe | Apr – Jun 2026 | Volume −15% |
| Beta price uplift in North America | Apr – Jun 2026 | Price +6% |
| COGS inflation, all regions | Apr – Jun 2026 | COGS +7% |
| Softer demand in Europe, all products | From May 2026 | Volume −3% |

## Methodology

**Sign convention.** Revenue is positive and costs are negative. A positive variance (Actual − Budget) is therefore always favorable.

**Materiality.** A variance is material when it is at least 20K **and** at least 4% of budget, by month, region and account.

**Revenue drivers.** Calculated by month, region and product. All effects are on net revenue, after discount:

| Driver | Formula |
|---|---|
| Volume | (Actual volume − Budget volume) × Budget price × (1 − Budget discount) |
| Price | Actual volume × (Actual price − Budget price) × (1 − Budget discount) |
| Discount | −Actual volume × Actual price × (Actual discount − Budget discount) |

The three effects add up exactly to the revenue variance. The notebook raises an error if they do not.

**Anomaly.** Each month is compared with the previous 12 months of the same region and account (at least 6 are required), using a robust z-score:

```
z = (metric − rolling median) / max(1.4826 × rolling MAD, 0.005)        anomaly: |z| > 3.5
```

The metric is the variance as a share of budget. For COGS it is the change in COGS rate (COGS / revenue) against budget, so that revenue movements do not trigger cost alerts. Median and MAD (median absolute deviation) keep one outlier from hiding the next.

**Persistence.** `unfavorable_streak` counts consecutive unfavorable months. A streak of 3 or more is marked `persistent`.

## Getting Started

Requires Python 3 (tested with 3.13). From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --sys-prefix --name fpa
```

On Windows, activate with `.venv\Scripts\activate` instead.

To explore interactively, run `jupyter notebook` and open the notebooks in `code/`. To run the whole pipeline in order from a bash shell:

```bash
cd code
for nb in generate build_pnl_variance driver_analysis anomaly_detection Dashboard; do
  jupyter nbconvert --to notebook --execute --inplace $nb.ipynb || break
done
```

This overwrites the notebook outputs and the CSV files in `data/`. The seed is fixed, so the values stay the same apart from floating-point rounding.

## Repository Structure

```
├── code/               Notebooks, run in the order below
├── data/
│   ├── generated data/ Synthetic dimension and fact tables
│   ├── pnl/            P&L by version
│   └── variance/       Variance, driver and anomaly results
├── docs/images/        Charts used in this README
└── requirements.txt
```

| Step | Notebook | Output |
|---|---|---|
| 1 | `generate.ipynb` | `dim_*.csv`, `fact_*.csv` in `data/generated data/` |
| 2 | `build_pnl_variance.ipynb` | `pnl_*.csv` in `data/pnl/`, `data/variance/actual_vs_budget_variance.csv` |
| 3 | `driver_analysis.ipynb` | `data/variance/driver_analysis.csv` |
| 4 | `anomaly_detection.ipynb` | `data/variance/anomaly.csv` |
| 5 | `Dashboard.ipynb` | Charts and exception tables in the notebook |

## Limitations

- **Detection results are optimistic.** All 12 injected COGS inflation points (4 regions × 3 months) are flagged, but the synthetic COGS rate has no random noise and the thresholds were chosen on this same data. Retune them for real data.
- **Flags need to be read together.** Of 816 region-account-months, 78 are material, 28 are anomalies and 240 are persistent. Only 14 are both material and anomalous. Many persistent variances are small.
- **Early months have no anomaly score**, because at least 6 months of history are required.
- **Forecasts do not project trends.** Open months simply equal the budget.

## Roadmap

- [ ] COGS decomposition into revenue and cost-rate effects
- [ ] Actual vs Forecast variance and trend-based forecasts
- [ ] EBITDA bridge and year-to-date view in the dashboard
- [ ] Automatically generated variance commentary
- [ ] Shared Python modules, automated tests and a one-command runner
