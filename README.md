# A/B Test Analysis: New Landing Page

## Question
Did the new landing page increase conversions compared to the old page, or is the difference just chance?

## Experiment
A fictional online shop tested a new landing page (shorter form, bigger product photos) against the old one from 1 to 21 September 2026. Users were randomly split into two groups: control saw the old page and treatment saw the new page. A conversion means the visitor placed an order in the same session. The new page costs money to maintain, so it is worth it only if it lifts conversion by at least 1 percentage point.

## Data Cleaning
Before testing I checked the data and found four problems:

- 1,180 rows where the group and the page shown did not match (a tracking bug). I removed them because we cannot tell which page the user really saw.
- 560 users who appeared in both groups. I removed them because they saw both pages, which would contaminate the result.
- 75 exact duplicate rows and 635 repeat visits by the same user. I kept only each user's first visit so every user is counted once.
- No missing values.

After cleaning, 118,628 users remained out of 120,995 rows (control 59,281, treatment 59,347), and no user appears in both groups.

## Hypotheses
- **Null hypothesis (H0):** The conversion rate of the new page equals the conversion rate of the old page.
- **Alternative hypothesis (H1):** The conversion rates of the two pages are different (two-sided).
- **Significance level:** alpha = 0.05
- **Test used:** two-proportion z-test, with a chi-square test as a cross-check and a 95% confidence interval for the difference.

## Results
| Group | Users | Conversions | Rate |
|---|---|---|---|
| Control (old page) | 59,281 | 7,095 | 11.968% |
| Treatment (new page) | 59,347 | 7,453 | 12.558% |

Difference: 0.590 percentage points. 95% CI: [0.217, 0.963]. p-value: 0.00195.

## What the p-value means
The p-value is 0.00195. If the old and new pages really had the same conversion rate, a gap this large between the two groups would show up by chance only about 0.2% of the time. That is rare, so we reject the null hypothesis. The p-value is not the probability that the hypothesis is true, and it does not tell us how big the difference is.

## Is the difference big enough to matter?
The new page converted 12.558% of visitors versus 11.968% for the old page, a lift of 0.59 percentage points. The 95% confidence interval for the true lift is 0.217 to 0.963 points. The whole interval is below the 1 percentage point the manager needs, so the result is statistically significant but too small to matter for the business.

## Recommendation
Do not switch to the new page. The lift is real but below the 1 percentage point the business needs.
