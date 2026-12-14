<h1 align="center">🏦 Advanced Credit Risk Modeling</h1>

<p align="center">
  <strong>From borrower default probabilities to portfolio losses and capital under stress</strong>
</p>

<p align="center">
  <a href="./Adv_Credit_Risk_Modeling_Final_Project.ipynb">📓 Analysis notebook</a> &nbsp;·&nbsp;
  <a href="./Adv_Credit_Risk_Modeling_Presentation.pptx">📊 Presentation</a> &nbsp;·&nbsp;
  <a href="./credit_risk_dataset.csv">🗂️ Loan data</a>
</p>

<p align="center">
  <strong>32,411 loans</strong> &nbsp; | &nbsp; <strong>0.9486 test AUC</strong> &nbsp; | &nbsp; <strong>$310.9M modeled exposure</strong>
</p>

## 🎯 What drives portfolio losses?

The three riskiest grades (R7–R9) account for **26% of exposure but 84% of expected loss**. This project investigates how well credit models identify those loans and how much losses could rise under adverse conditions.

We compare traditional credit scorecards with gradient-boosted trees, calibrate the predicted probabilities of default (PD), and use them to estimate portfolio losses, capital requirements, and the effects of lending decisions.

## 📊 Model comparison

We tested two sets of predictors to separate borrower information from the lender’s own assessment.

- **Family A · Application only** excludes the lender’s grade and interest rate. It measures how much risk we can identify before pricing a loan.
- **Family B · Full information** includes both fields. It measures how well we can rank loans already on the books.

| Family B model | Test ROC AUC | Gain over Scorecard B |
| :--- | ---: | ---: |
| **XGBoost** | **0.9486** | **+0.0703** |
| Monotone XGBoost | 0.9307 | +0.0524 |
| Logistic regression | 0.8915 | +0.0132 |
| Weight of Evidence scorecard B | 0.8783 | — |

Application-only boosting achieved approximately **0.906 AUC**. The gap matters because a model that relies on the lender’s grade and price cannot independently set those terms for a new applicant.

## 🔬 How we built and validated the models

1. **Prepare the loan data.** We removed 170 duplicate or invalid records from 32,581 rows. A stratified 70/30 split preserved the roughly 21.9% default rate across 22,687 training loans and 9,724 test loans.
2. **Build interpretable scorecards.** We estimated imputation values, outlier caps, and bin boundaries on training data only. We used Weight of Evidence (WoE) to transform predictors and Information Value (IV) to screen them before fitting logistic scorecards.
3. **Select and calibrate.** XGBoost led on cross-validation AUC (0.9449). We then used isotonic regression to calibrate its probabilities before estimating losses.
4. **Check performance.** The model passed **10 of 12** validation criteria. The highest-risk tenth of loans had a default rate **4.6 times** the portfolio average. After calibration, the Brier score was **0.0519** and expected calibration error was **0.0047**.

<details>
<summary><strong>How we handled rare defaults and correlated losses</strong></summary>

- **Bayesian estimation** uses a Beta-Binomial model to quantify uncertainty when a grade contains few observations.
- **Pluto–Tasche bounds** provide conservative PD estimates for grades with few or zero observed defaults.
- **The Vasicek single-factor model** links defaults through a shared economic shock. The analysis also explores how stronger tail dependence affects economic capital.

</details>

## 📉 Expected loss and stress testing

For each loan, we estimate expected loss and then sum across the portfolio.

$$
\mathrm{EL}_i = \mathrm{PD}_i \times \mathrm{LGD}_i \times \mathrm{EAD}_i
$$

We use the original loan amount as exposure at default (EAD) and assume **45% baseline loss given default (LGD)** because the dataset lacks recovery histories. These assumptions yield **$34.64M in expected loss** and **$12.54M in modeled internal ratings-based (IRB) capital**.

| Portfolio measure | Baseline | Severely adverse scenario |
| :--- | ---: | ---: |
| Exposure-weighted probability of default | 24.8% | 41.8% |
| Expected loss as a share of exposure | 11.1% | 25.1% |
| Share of exposure in IFRS 9 Stage 2 | 34% | 65% |

Under the severe scenario, **49% of loans fell by at least two rating grades**. The notebook also tests borrower income, loan pricing, and grade shocks, then uses reverse stress testing to identify when expected loss doubles.

## ⚖️ Lending strategy and limitations

In a historical simulation, approving only loans with positive estimated profit retained **52%** of the sample. The default rate among retained loans was **3.5%**, compared with **21.9%** across the full sample.

The dataset covers accepted loans only and lacks origination dates. That limits what we can infer about rejected applicants and future performance. Validation also flagged sensitivity to input errors and disparities across homeownership groups. Both require further review before any lending use.

## 🚀 Explore the project

For a quick overview, start with the [presentation](./Adv_Credit_Risk_Modeling_Presentation.pptx). Slides 13–16 cover model selection and validation. Slides 21–23 connect loss estimates to capital, stress scenarios, and lending decisions.

To inspect the analysis locally, clone the repository and open the notebook in JupyterLab.

```bash
git clone https://github.com/vkancharana1/Advance_Credit_Risk_Modeling.git
cd Advance_Credit_Risk_Modeling
jupyter lab Adv_Credit_Risk_Modeling_Final_Project.ipynb
```

Keep `credit_risk_dataset.csv` alongside the notebook. Before running all cells, check the data path and install any missing packages imported by the notebook.

---

<p align="center">
  <strong>QRAM 8640 · Advanced Credit Risk Modeling · Fall 2026</strong><br>
  <a href="https://github.com/vkancharana1">Venkata Sai Prasad Kancharana</a>
</p>
