# Which topics did Year 11 find hardest? A question-level analysis of mock exam results

An Excel analysis of Higher Tier GCSE Maths mock exams (Papers 1 and 2) for a cohort of 218 Year 11 students across 8 classes.

![Dashboard](dashboard.png)

## The question

Which topics and strands should teachers prioritise in revision, and does that differ between classes?

## The data

- Two mock papers, 80 marks each, split into 56 question parts in total.
- Marks for 218 students in 8 classes at a UK secondary school.
- **Anonymisation:** names and exam numbers were removed, classes were relabelled A–H, and student order was shuffled. This repository contains **aggregates only** (totals by question, topic, strand and class). No student-level data is included.
- [Add if you obtain it: Shared with the school's permission.]

## The method

1. **Topic map:** every question part was mapped to a GCSE strand (Number, Algebra, Ratio & proportion, Geometry & measures, Probability, Statistics) and a specific topic (34 in total). The mapping is a judgement call based on question content.
2. **Facility:** for each question and topic, facility = marks scored ÷ marks available. A low facility means the cohort found it hard.
3. **Class comparison:** classes differ widely in overall attainment (the classes appear to be ability-grouped), so raw class-by-strand scores mainly show which class is strongest. I compared each strand against that class's own average instead.
4. **Build:** the working file used Excel formulas (`SUMIFS`, `COUNTIF`, `AVERAGEIF`, `SUMPRODUCT`, `LOOKUP`, `INDEX/MATCH`), conditional-format heatmaps and charts. Results were checked against an independent calculation.

## What I found

- **Weakest topics (% of marks scored):** simultaneous equations (10%), bounds and error intervals (11%), sequences (26%), circle theorems (26%) and coordinate geometry (29%).
- **Strands overall:** Number was strongest (69%), followed by Probability (60%), Ratio & proportion (55%) and Statistics (55%). Geometry & measures (42%) and Algebra (41%) were weakest.
- **Algebra stood out:** after adjusting for each class's overall attainment, algebra was below that class's own average in **all 8 classes**, regardless of ability group.
- **Grades:** mean marks were 42.6/80 (Paper 1) and 39.4/80 (Paper 2); 39% and 43% of students reached grade 7+ on the respective papers.

**Suggested action:** prioritise algebra (especially simultaneous equations and sequences) across all groups, then geometry (circle theorems, coordinate geometry).

## Limitations

- A single mock sitting, so small differences between classes (a few percentage points) are likely noise.
- Several of the weakest topics are single questions near the end of a paper, so low scores may partly reflect time pressure or question difficulty, not only the topic.
- Grade boundaries are the school's thresholds for an 80-mark paper, not official boundaries.
- Topic mapping involves judgement; different mappings could change the topic ranking.

## Files

- `QLA_Analysis_Portfolio_aggregate_only.xlsx`: the full workbook (dashboard, class-by-strand tables, topic and question analysis, topic map, grade boundaries).
- `dashboard.png`: screenshot of the dashboard.

## Next steps

- Rebuild the pipeline in SQL (marks tables, joins and aggregations) as an alternative to the Excel formulas.
- Recreate the dashboard in Power BI.

## Tools

Excel (formulas, conditional formatting, charts). [Add SQL or Power BI links here once built.]

---

*Uchechi Umeyor* · [LinkedIn](https://www.linkedin.com/in/uchechi-umeyor-1218392b3)
