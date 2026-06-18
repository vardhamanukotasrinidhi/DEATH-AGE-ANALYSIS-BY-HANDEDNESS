# Handedness and Longevity: A Bayesian Analysis

An empirical investigation into whether there is a statistically measurable difference in the lifespan of left-handed versus right-handed individuals, built using Bayesian probability modeling and historical mortality data.

## 📌 Project Overview
This project replicates and expands upon classic statistical studies investigating handedness and longevity. Because historical data on handedness is heavily skewed by changing societal trends (e.g., left-handedness being actively discouraged in the early-to-mid 20th century), a naive comparison of death ages yields biased results. This project implements a **Bayesian framework** to control for birth-year trends and accurately estimate the probability distributions of age at death.

## 🛠️ Key Contributions & Methodology

* **Bayesian Probability Modeling:** Built a probabilistic model in Python utilizing Bayes' Theorem to infer the mean age of death for both left-handed (LH) and right-handed (RH) cohorts.
* **Probability Distribution Functions:** Computed and extrapolated $P(\text{LH} \mid A)$ and $P(\text{RH} \mid A)$ (the probability of being left/right-handed given a specific age of death, $A$) across ages 0–100.
* **Data Pipelines & EDA:** Cleaned, structured, and merged a 1986 handedness survey dataset with CDC mortality data using **Pandas** and **NumPy**.
* **Data Visualization:** Engineered data-driven visualizations using **Matplotlib**, including birth-year trend charts (capturing the artificial rise in reported left-handedness over time) and age-of-death probability distribution plots.
* **Statistical Insights:** Delivered clear interpretations of the data, separating actual statistical differences from chronological artifacts caused by shifting demographic baselines.

## 📊 Core Mathematical Approach

The model utilizes Bayes' theorem to calculate the probability of death at a certain age $A$ given a person's handedness ($H$):

$$P(A \mid H) = \frac{P(H \mid A) \cdot P(A)}{P(H)}$$

Where:
* $P(A \mid H)$ is the probability distribution of age at death given handedness (what we want to find).
* $P(H \mid A)$ is the observed or extrapolated fraction of people who die at age $A$ who are handed $H$.
* $P(A)$ is the overall probability of dying at age $A$ (sourced from CDC mortality tables).
* $P(H)$ is the overall probability of being left or right-handed in the general population.

## 💻 Tech Stack & Libraries
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib
* **Environment:** Jupyter Notebook / VS Code

## 📈 Key Findings
* Successfully mapped out the age-at-death distributions, revealing how demographic shifts in reported left-handedness over the 20th century heavily bias unadjusted historical averages.
* The completed visualizations clearly distinguish between true mortality risk factors and artifacts caused by the changing baseline population of left-handers.
