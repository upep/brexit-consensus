# Can there be consensus on Brexit?

**Research question:** *Is there consensus on Brexit among people who are on the same side, and what divides them?*

This project analyses a [Pol.is](https://pol.is) conversation about Brexit. Participants submitted statements and voted on each other's statements (agree / disagree / pass). We use those votes to map the opinion space, find opinion groups, and separate the statements everyone agrees on from the ones that split the groups.

The repository contains:

- the analysis notebook (`brexit_rq1_consensus.ipynb`)
- the project poster (`<poster-file>`)
- an interactive HTML interface for exploring the results (`<index.html>`)

---

## Data

Source: [compdemocracy/openData, `brexit-consensus`](https://github.com/compdemocracy/openData/tree/master/brexit-consensus)

| File | Used for |
| --- | --- |
| `comments.csv` | Text of each statement and its moderation status |
| `participants-votes.csv` | One row per participant, one column per statement (`1` = agree, `-1` = disagree, `0` = pass, empty = did not vote), plus the group Polis computed (`group-id`) |

The data is not redistributed here. Download the two files from the link above and place them where the notebook expects them (see [Getting started](#getting-started)). Please check the source repository for its license and citation requirements.

---

## Method

The notebook follows eight steps:

1. **Data preparation.** Statements are split into two kinds. *Profile* statements describe the participant (e.g. "I voted Remain", "working class", "speaks a European language") and are used only to describe groups afterwards. *Opinion* statements are used to build the opinion space and the groups. This avoids clustering people on facts about themselves instead of on their opinions. Statements rejected by moderation are dropped, and so are participants with fewer than 7 opinion votes (Polis uses the same cut-off).
2. **Participant profile.** Share of participants agreeing with each profile statement, to check whether participants really are "on the same side".
3. **Opinion space (PCA).** Each participant's votes are projected to 2 dimensions, so that people who vote alike appear close together. The statements driving each axis are printed.
4. **Opinion groups (k-means).** k = 2 to 6 are tried, and k is chosen by silhouette score. The result is compared with the groups Polis computed using the Adjusted Rand Index (ARI).
5. **Group description.** Profile statements are compared across groups (class, language, freedom of movement, and so on).
6. **Consensus and division.** For every statement and group, an agree and a disagree rate is computed with a Polis-style correction, `(votes_for + 1) / (votes + 2)`.
   - *Consensus (agree):* agree rate ≥ 60% in **every** group
   - *Consensus (reject):* disagree rate ≥ 60% in **every** group
   - *Divisive:* statements with the largest agree-rate gap between groups
   - Each group also gets "representative" statements, where it agrees much more than the other groups.
   - A statement only counts if every group has at least 5 votes on it.
7. **Robustness.** Missing votes are filled with the participant's mean vote instead of 0 and the groups are compared (ARI). A 200-sample bootstrap counts how often each statement comes out as consensus.
8. **Answer to RQ1.** An automatic summary of the numbers for the poster.

### Choices that affect the results

- Missing votes are treated as `0` (pass) in the main analysis. Section 7 tests an alternative.
- The consensus threshold is 60% (`CONSENSUS_THR`) and the minimum votes per group is 5 (`MIN_GROUP_VOTES`). Both are parameters at the top of the notebook.
- The thematic grouping of statements (e.g. "Labour strategy", "EU & economy") was assigned manually.

---

## Key findings


- **Same side.** The conversation is almost entirely Remain voters, so the groups found are divisions *within* Remain.
- **Consensus.** About 47% of opinion statements are shared ground. Examples: the referendum oversimplified the question, the Northern Ireland border has been neglected, and the Single Market matters. Pro-Leave claims are rejected by every group.
- **Division.** - Most consensual themes: NI border, Tories & government, Brexit outcome
- Most divisive themes:   Priorities, Labour strategy, Left critique of EU
- Top divisive statement: #8 Labour should oppose the Brexit process.
- **Groups.** 2 opinion groups found (silhouette 0.13); sizes [90, 91].
- **Robustness.** 15 of the 20 consensus statements (12 of 16 agreed, 3 of 4 rejected) stayed consensus in at least 90% of 200 resamples, so the shared ground does not depend on the exact sample.
### Limitations

- Small sample (about 200 participants, about 11 statement authors).
- Self-selected participants, with essentially no Leave voters, so this says nothing about Leave–Remain disagreement.
- Missing votes are treated as "pass".
- The 60% threshold is a judgement call.

---

## Getting started

### Requirements

- Python 3.9+
- `numpy`, `pandas`, `matplotlib`, `scikit-learn`, `jupyter`

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

### Run it

1. Download `comments.csv` and `participants-votes.csv` from the [data source](https://github.com/compdemocracy/openData/tree/master/brexit-consensus).
2. Open the notebook:
   - **Google Colab:** upload the CSV files to the Files panel (`/content/`). This is what the notebook is set up for by default.
   - **Locally:** put the CSVs next to the notebook and change `BASE = "/content/"` in the first code cell to `BASE = "./"`.
3. Run all cells in order.

Results are reproducible: the random seed is fixed (`RANDOM_STATE = 42`).

### Outputs

Running the notebook writes the following files to the working directory.

| File | Content |
| --- | --- |
| `fig_opinion_map.png` | PCA opinion map: our groups vs. Polis groups |
| `fig_group_profile.png` | Profile of each opinion group |
| `fig_heatmap.png` | Agree rate of every statement in every group |
| `fig_consensus_vs_divisive.png` | Consensus vs. divisive statements (poster chart) |
| `fig_themes.png` | Which themes divide the groups most |
| `rq1_statement_stats.csv` | Per-statement, per-group agree/disagree rates, gap, and type |
| `rq1_opinion_map.csv` | PCA coordinates and group for each participant |

The two CSVs feed the HTML interface.

---

## Repository structure

```
.
├── brexit_rq1_consensus.ipynb   # full analysis
├── <poster-file>                # project poster
├── <index.html>                 # interactive UI
└── README.md
```

---

## Credits

- Data: Pol.is conversation on Brexit, published in the [compdemocracy/openData](https://github.com/compdemocracy/openData) repository.
- Method inspired by the approach Pol.is itself uses: PCA on the vote matrix, clustering into opinion groups, and a correction for small vote counts.
- Authors: Salma Swaidan, Alisa Aleshina, A.Y.M. Mahady Hasan Limon,David Gámez, Master MIAGE 2IS Term Project ,2026
