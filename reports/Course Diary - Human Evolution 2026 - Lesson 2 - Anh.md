For lesson 02-05 (2026.04.14-2026.04.17), by Dr. Vladimir Jovanovic

# <font color="#c28100"> Lesson 02: Speciation and humans </font>
## 1) Highlight of the lesson:
### 1.1) Important question to ask ourselves:
- What is a species? How a species defined and differentiated (species boundary)? --> The data gap --> Discoveries were made on Human Evolutionary research when data get richer and get investigated deeper, shown by example of "Evolutionary story of Humans" in 2008, 2019, and 2024.
- How species arise? Speciation by geographic  and reproductive isolation between populations. 
	- Types of geographic isolation: Sympatric, parapatric, and allopatric speciation.
	- Reproductive isolation: 
		- Pre-zygotic Isolating Mechanisms: Temporal, Ecological, Behavioral, Machanical
		- Post-zygotic Isolating Mechanisms: Hybrid Inviability, Hybrid Infertility, Hybrid Breakdown
	 - Evolutionary mechanisms: Mutations, Migrations (Gene flow), Genetic drift, Natural Selection
	-> All together of the above mechanisms create micro- and macro- evolutionary processes that give rise to new species

## 1.2) Genetics and simulations
There are multiple functions and equations to simulation the evolutionary process mathematically: Hardy–Weinberg equilibrium, logistics, Fisher-Wright population model, Markov models (Molecular Evolution/Substitution Models), Adaptive Dynamics models, ...

Some fun activities: 

Genie - a genetic drift model (game): https://cartwrig.ht/apps/genie/
Castillo, A. I., Roos, B. H., Rosenberg, M. S., Cartwright, R. A., & Wilson, M. A. (2022). Genie: An interactive real-time simulation for teaching genetic drift. _Evolution: Education and Outreach_, _15_(1), 3.

A game of survival! https://coolsciencelab.com/who_wants_to_live_a_million_years.htm

## 2) Practical part
### 2.1) Practical Exercise 1
> [!Question]
> Identify which species does the selected skull belongs to.

Mine 100% is ==***Homo sapiens***==.
![[Pasted image 20260414223408.png|250]]![[Pasted image 20260414223353.png|254]]

**Measurement information:** 

|       | Measurement (in cm/ or specified) |
| ----- | --------------------------------- |
| Teeth | 16 * 2 = 32 teeth                 |
| GOL   | 18.5                              |
| BBH   | 16.1                              |
| NPH   | 8.1                               |
| BPL   | 15.5                              |
| XCB   | 12.6                              |
| ZYB   | 9.2                               |

**Measuring methods:**
Pérez-Claros, J. A., Jiménez-Arenas, J. M., & Palmqvist, P. (2015). Neurocranium versus face: a morphometric approach with classical anthropometric variables for characterizing patterns of cranial integration in extant hominoids and extinct hominins. PLoS One, 10(7), e0131055.

![[Pasted image 20260414223725.png]]


### 2.2) Practical Exercise 2
> [!Question]
> Is there a difference among species of the genus Homo in the endocranial volume?

In this exercise, I was provided with a sample dataset from professor Jovanovic, derived from the two papers:
- **Neubeuer et al 2018:** Neubauer, S., Hublin, J. J., & Gunz, P. (2018). The evolution of modern human brain shape. _Science advances_, _4_(1), eaao5961.
- **Pearce et al 2013:** Pearce, E., Stringer, C., & Dunbar, R. I. (2013). New insights into differences in brain organization between Neanderthals and anatomically modern humans. _Proceedings of the Royal Society B: Biological Sciences_, _280_(1758).

The data then analysed with PAST software (https://www.nhm.uio.no/english/research/resources/past/). 
#### 2.2.1) Analysis of **Neubeuer et al 2018** dataset
![[Pasted image 20260414230824.png]]'
***Figure**: Violin and box plots showing differences in endocranial volume among species of the genus Homo.*

| Statistics | Erectus  | Heidelbergensis | Neanderthal | Sapiens  |
| ---------- | -------- | --------------- | ----------- | -------- |
| N          | 3        | 2               | 8           | 20       |
| Min        | 838      | 1162            | 1213        | 1237     |
| Max        | 878      | 1249            | 1747        | 1813     |
| Sum        | 2566     | 2411            | 11593       | 29702    |
| Mean       | 855.3333 | 1205.5          | 1449.125    | 1485.1   |
| Std. error | 11.85093 | 43.5            | 67.20343    | 29.379   |
| Variance   | 421.3333 | 3784.5          | 36130.41    | 17262.52 |
| Stand. dev | 20.52641 | 61.51829        | 190.08      | 131.3869 |
| Median     | 850      | 1205.5          | 1455.5      | 1491.5   |
| 25 prcntil | 838      | 1162            | 1267.5      | 1377.5   |
| 75 prcntil | 878      | 1249            | 1615        | 1566     |
| Mode       | NA       | NA              | NA          | NA       |
| Skewness   | 1.090291 | 0               | 0.283676    | 0.446268 |
| Kurtosis   | -2.33333 | -2.75           | -1.12157    | 0.945575 |
| Geom. mean | 855.1701 | 1204.715        | 1438.318    | 1479.653 |
| Harm. mean | 855.0077 | 1203.93         | 1427.675    | 1474.266 |
| Coeff. var | 2.399814 | 5.103135        | 13.11688    | 8.847006 |
***Table**: Descriptive statistics of the provided sample.*

Because: 
- The variable `Endocranial volume`, is continuous.
- I want to compare more than two independent groups: _H. erectus_, _H. heidelbergensis_, _H. neanderthalensis_, and _H. sapiens_.
- The sample sizes are very small and highly unbalanced (`n=2`, `3`, `8`, `20`).
- With `n=2` and `n=3`, it is basically impossible to assess normality properly, so a standard one-way ANOVA is hard to justify.

--> **Kruskal–Wallis test** for overall difference among species.

![[Pasted image 20260414232025.png|413]]
***Figure**: Kruskal–Wallis test result from the PAST software.*

--> We reject the null hypothesis that all species have the same distribution/median endocranial volume. 
A Kruskal–Wallis test showed a significant difference in endocranial volume among the Homo species, **H = 12.1, p = 0.007**.

After that, I do post hoc pairwise comparisons with **Dunn’s test** and a multiple-testing correction.

![[Pasted image 20260415000131.png]]
***Figure**: Dunn’s post hoc test with Bonferroni correction (to correct p-values for multiple group testing)*

Using **α = 0.05**, Bonferroni-corrected Dunn results are:
- **Erectus vs Sapiens**: **p = 0.01542** → ==**significant**==
- **Erectus vs Neanderthal**: **p = 0.09184** → not significant
- **Erectus vs Heidelbergensis**: **p = 1.000** → not significant
- **Heidelbergensis vs Neanderthal**: **p = 0.6329** → not significant
- **Heidelbergensis vs Sapiens**: **p = 0.2548** → not significant
- **Neanderthal vs Sapiens**: **p = 1.000** → not significant

The overall Kruskal–Wallis test indicated a significant difference in endocranial volume among species, and Dunn’s post hoc test with Bonferroni correction showed that **only H. erectus ==differed significantly== from H. sapiens**.

The median are:

- **H. erectus**: **850**
- **H. heidelbergensis**: **1205.5**
- **H. neanderthalensis**: **1455.5**
- **H. sapiens**: **1491.5**

This suggests the pattern:  
**Erectus lowest → Heidelbergensis intermediate → Neanderthal and Sapiens highest and fairly similar.**

#### 2.2.2) Analysis of **Pearce et al 2013** dataset
![[Pasted image 20260415002053.png]]
***Figure**: Violin and box plots showing differences in endocranial volume among species of the genus Homo.*

|            | Denisovan | Heidelbergensis | Neanderthal | Sapiens  |
| ---------- | --------- | --------------- | ----------- | -------- |
| N          | 3         | 8               | 27          | 43       |
| Min        | 970       | 698             | 871         | 1103     |
| Max        | 1160      | 1119            | 1350        | 1614     |
| Sum        | 3173      | 8119            | 30138       | 57159    |
| Mean       | 1057.667  | 1014.875        | 1116.222    | 1329.279 |
| Std. error | 55.33635  | 49.08427        | 24.76225    | 18.77716 |
| Variance   | 9186.333  | 19274.13        | 16555.56    | 15161.02 |
| Stand. dev | 95.84536  | 138.8313        | 128.6684    | 123.1301 |
| Median     | 1043      | 1068            | 1112        | 1339     |
| 25 prcntil | 970       | 969.5           | 1032        | 1246     |
| 75 prcntil | 1160      | 1102            | 1214        | 1424     |
| Mode       | NA        | NA              | NA          | 1437     |
| Skewness   | 0.672485  | -2.08921        | -0.20619    | 0.03824  |
| Kurtosis   | -2.33333  | 4.637599        | -0.74288    | -0.52209 |
| Geom. mean | 1054.803  | 1005.016        | 1108.894    | 1323.678 |
| Harm. mean | 1051.978  | 993.3797        | 1101.39     | 1318.05  |
| Coeff. var | 9.061963  | 13.67964        | 11.52713    | 9.262921 |
***Table**: Descriptive statistics of the provided sample.*

Similarly, because: 
- The variable `Endocranial volume`, is continuous.
- I want to compare more than two independent groups: _Denisovan_ (instead of_H. erectus_ in the above dataset), _H. heidelbergensis_, _H. neanderthalensis_, and _H. sapiens_.
- The sample sizes are very small and still highly unbalanced (`n=3`, `8`, `27`, `43`).
- Besides small sample size, with unequal sample sizes, classical ANOVA is more sensitive to assumption we want to test.

![[Pasted image 20260415002426.png|414]]
***Figure**: Kruskal–Wallis test result from the PAST software.*

--> We reject the null hypothesis that all species have the same distribution/median endocranial volume. 
A Kruskal–Wallis test showed a significant difference in endocranial volume among the Homo species, **Hc​=41.56**, **p = 4.982 × 10⁻⁹**

After that, I do post hoc pairwise comparisons with **Dunn’s test** and a multiple-testing correction.

![[Pasted image 20260415002452.png]]
***Figure**: Dunn’s post hoc test with Bonferroni correction (to correct p-values for multiple group testing)*

Using **α = 0.05**, Bonferroni-corrected Dunn results are:
- Denisovan vs Sapiens: **p = 0.02956** → ==**significant
- Heidelbergensis vs Sapiens: **p = 2.77 × 10⁻⁵** → ==**significant
- Neanderthal vs Sapiens: **p = 1.471 × 10⁻⁶ ** → ==**significant**==
- all other pairs → not significant

There is a strong overall difference among taxa, and **H. sapiens** has significantly larger endocranial volume than **Denisovan**, **H. heidelbergensis**, and **H. neanderthalensis**. The other three do not differ significantly from one another in this dataset.

The medians are:

- Denisovan: **1043**
- Heidelbergensis: **1068**
- Neanderthal: **1112**
- Sapiens: **1339**

This suggests the pattern:  
**Denisovan ≈ Heidelbergensis ≈ Neanderthal < Sapiens**

#### 2.2.3) Conclusion

The analysis of the two datasets from different papers suggests that the results are not fully consistent across studies. Both datasets support differences between **H. sapiens** and some smaller-brained Homo taxa, such as **Denisovan** or **H. erectus**. However, the evidence that **H. sapiens** has a larger endocranial volume than **H. neanderthalensis** and **H. heidelbergensis** is mixed across datasets.

This inconsistency may reflect the limited and uneven sample sizes typical of fossil datasets, as well as differences in sample composition between studies. In summarize:

- different **sample composition**
- different **taxa included**
- different **sample sizes**
- different **inclusion criteria**
- normal uncertainty from small fossil datasets

### 2.3) Practical Exercise 3
> [!Question]
> Can we identify the species to which a newly found skull belongs, if we have some of its measures?

Yes, we can try to identify an unknown skull by adding its measurements to a reference dataset of specimens with known species labels and analysing the data using linear discriminant analysis (LDA). This approach compares the unknown specimen with predefined groups and assigns it to the group to which it is morphometrically most similar.

Unknown specimens were classified by linear discriminant analysis using reference groups PAN, NEANDERTHAL, and SAPIENS.

To do this in PAST software, we put the ordinal values in the right fields, and named the unknown samples as "?", in the group column so that they were excluded from model fitting but classified by the trained model.

Classification confidence was assessed using the jackknifed reclassification of the known specimens together with the position of the unknowns relative to group centroids and 95% ellipses. Classifier showed high classification performance, with accuracy of 98.67%. We have the confusion matrix as follows:

|             | PAN | NEANDERTHAL | SAPIENS | Total |
| ----------- | --- | ----------- | ------- | ----- |
| PAN         | 45  | 0           | 0       | 45    |
| NEANDERTHAL | 0   | 14          | 1       | 15    |
| SAPIENS     | 0   | 3           | 237     | 240   |
| Total       | 45  | 17          | 238     | 300   |

We can say that, the classifier works almost perfect classification of **PAN**, very high classification of **SAPIENS**, and only minor overlap between **NEANDERTHAL** and **SAPIENS**. This also shows on the clustering discriminant plot.


![[Pasted image 20260415012742.png]]
***Figure**: The discriminant plot is shown with Axis 1 vs Axis 2, 95% ellipses, group labels, and group legend.*

From the classifier result, Anh1 is classified as SAPIENS, and Anh2 is classified as PAN. Looking further into the plot, **Anh1** (red dot) plots within the **SAPIENS** cluster and is therefore also best classified as **Homo sapiens**. **Anh2** (blue dot) lies closer to the **PAN** cluster than to the other groups, but its position is less clear, so it could be assigned to **PAN** with lower confidence or assigned as an **ambiguous between PAN and SAPIENS**. We need more evidence to know if Anh2 a new species or not.

