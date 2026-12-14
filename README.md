# Targeted Fuel Subsidy System

**Predicts which households will struggle with fuel costs, then decides who gets help from a fixed RM120,000.**

**Case study with a scenario tool:** <https://syedahafsa135.github.io/projects/fuel-subsidy.html>

![Excel dashboard at the baseline policy](images/dashboard-baseline.png)

*The Excel dashboard at the baseline policy: 143 households funded and all 8 policy checks pass.*

## The problem

In this course case, a state wants to stop giving every household the same fuel subsidy. Petrol would rise from RM2.05 to RM3.20 a litre. The first monthly budget is RM120,000, which can't cover all 435 eligible households, so the state needs a fair way to choose.

## My role

This was a group project with 4 people for TTTU6314 Business Intelligence and Analytics at UKM.

- **I did** the RapidMiner analysis and the predictive modelling. I also presented the pitch and answered the Q&A.
- **The team built** the optimisation model, the scenarios and the dashboard together.
- **In my individual version** I added a calibration check and a tougher rule for the optimiser to beat.

## What we did

1. **Data.** 500 simulated households, 12 columns, no missing values. I added 11 columns and log-transformed income and fuel burden, because both were very skewed.
2. **Prediction.** I trained a linear regression on 7 household features to predict fuel burden. I turned the result into a probability that fuel takes 10% or more of income. I left out fuel litres, because burden is calculated from them.
3. **Optimisation.** A model with 1,000 decision variables picks who is funded and how much they get. Each payment is RM600 plus a top-up of up to RM600. At least 60% of the money must go to lower-income (B40) households.
4. **Testing.** We ran 15 scenarios and a fairness review.

![RapidMiner process](images/rapidminer-process.png)

*My RapidMiner process: filter, cross-validate, train the regression, then score all 500 households.*

![OpenSolver model window](images/opensolver-model.png)

*The optimisation set-up in OpenSolver: one objective, 1,000 variables, 7 constraints.*

## Key results

| Result | Value |
|---|---|
| Households funded | 143 of 435 eligible |
| Budget used | RM120,000 (100%) |
| Money going to B40 households | 89.2% |
| Average payment | RM839.16 |
| Funded households that really are in hardship | 92% |
| Hardship households reached | 132 of 190 (69.5%) |
| Policy checks passed | 8 of 8 |

**The prediction.** Squared correlation was 0.827 in 10-fold cross-validation. The Brier score was 0.084, where 0 is perfect. As a benchmark, logistic regression reached an AUC of 0.948.

**Compared with simpler rules, using the same RM120,000:**

| Rule | Benefit score | Gain from optimising |
|---|---|---|
| Flat RM600, by hardship rank | 100,902.39 | +5.9% |
| Flat RM1,200, by hardship rank | 104,935.86 | +1.8% |
| RM600 plus full top-up, by rank (my own rule) | 106,075.88 | +0.7% |
| **Optimised plan** | **106,812.62** | |

My own rule funded 130 households and left RM255.28 unspent.

**Fairness.** Rural households are 27% of eligible households and received 39.6% of the money. No rural quota was switched on.

![ROC curve for logistic regression](images/roc-logistic.png)

*Logistic regression as a benchmark: AUC 0.948, the best of the five classifiers I compared.*

![Dashboard after changing alpha to 0.6](images/dashboard-alpha-06.png)

*The same dashboard after one setting changes (α from 0.8 to 0.6): 176 households, smaller payments.*

## Tools

RapidMiner, Excel, OpenSolver, PowerPoint.

## The workbook

[`workbook/Fuel_Subsidy_Model.xlsx`](workbook/Fuel_Subsidy_Model.xlsx)

The 11 sheets cover the data, the optimisation model, the dashboard, the 15 scenarios, the fairness tables and my own checks (`My_Extensions`). You can read it in Excel as it is. To solve it again after changing a setting, install the free [OpenSolver](https://opensolver.org/) add-in, open the Data tab and click Solve.

## Limitations

- The households are simulated. This shows how the method works, not real outcomes.
- The data has no hardship label. We defined hardship as spending 10% or more of income on fuel.
- A prediction can be wrong for one household. One family with a 14.7% burden narrowly missed out while another at 5.9% was funded.
- 58 of the 190 households in hardship were not reached, because the budget ran out.

## Folder structure

```
fuel-subsidy-optimisation/
├── README.md
├── images/     screenshots of the dashboard, RapidMiner and OpenSolver
└── workbook/   Fuel_Subsidy_Model.xlsx
```

---

Author: Syeda Hafsa · [Portfolio](https://syedahafsa135.github.io/) · [LinkedIn](https://www.linkedin.com/in/syeda-hafsa-140324224)
