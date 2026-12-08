# 120 Years of Olympic History – Data Analysis & Classification

Team mini-project at the Technion (Industrial Engineering & Management), analyzing ~271,000 athlete records from the Olympic Games (1896–2016).

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Research questions
1. Do gold medalists differ in average age from bronze medalists? (Does experience pay off?)
2. Can an athlete's basic physical profile (height, weight, age, sex) predict which type of sport they compete in?

## What we did
- **Data cleaning:** filled missing age, height and weight with the mean of the athlete's sex and sport group; removed 1,385 duplicate rows.
- **Exploratory analysis:** visualized distributions of sex, age, countries, sports and host cities, and examined relationships between variables.
- **Hypothesis testing:** bootstrap (5,000 resamples) 95% confidence interval for the difference in mean age between gold and bronze medalists.
- **Classification:** k-nearest-neighbors model assigning athletes to one of three sport categories – Ball games, Strength sports, Agility sports – with k tuned by 5-fold cross-validation.

## Key findings
- Female participation grew steadily over the years.
- Medal win rate (normalized by number of competitors) rises from age 15 to about 22, then stays roughly flat at 15–16%.
- No significant age difference between gold and bronze medalists (95% CI: −0.11 to 0.16 years).
- The kNN classifier reached **86% accuracy** (precision 0.86, recall 0.83); the optimal k was 5.

## Limitations
The model relies on only four physical features, and imputing missing values by group means may distort the distributions. The classifier covers only the nine sports selected for the three categories.

## How to run
Download `athlete_events.csv` from the Kaggle dataset "120 years of Olympic history: athletes and results", place it next to the notebook, and run `olympics project.ipynb`.
