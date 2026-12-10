---
name: aedt-audit
description: Compute hiring bias-audit tables from an applicant export with the open-source aedt-audit package - NYC Local Law 144 selection or scoring rates and impact ratios by sex, race/ethnicity and their intersection, the EEOC four-fifths adverse-impact flag, significance tests, and year-over-year drift. Use when someone shares applicant, candidate or ATS data (.csv or .xlsx) and asks for a bias audit, adverse impact analysis, impact ratios, the four-fifths or 80% rule, LL144 or AEDT compliance numbers, or a check on whether a screening, scoring or ranking tool treats groups differently.
license: Apache-2.0
---

# AEDT bias audit

Run `aedt-audit` on the person's data, then explain the result in plain
language. The package does all the arithmetic. Your job is to get the input
right, choose the right mode, and interpret the tables without overstating
what they mean.

Never compute rates, impact ratios or significance by hand or with ad-hoc
pandas. Every number you report must come from the tool's output.

## 1. Install

```bash
pip install 'aedt-audit[excel]'    # Python 3.10+; the extra adds .xlsx input
aedt-audit --version
```

If pip refuses on a system-managed Python, add `--break-system-packages` or
use a virtual environment.

## 2. Inspect the data before running anything

The tool needs one row per person assessed and three things per row:

| Needed | Tool default | Notes |
|---|---|---|
| Sex | `sex` column | Other names: pass `--sex COL` |
| Race/ethnicity | `race_ethnicity` column | Other names: pass `--race COL` |
| Result | `--outcome COL` or `--score COL` | Exactly one of the two, always required |

Open the file, list the columns and the distinct values of the candidate
columns, and confirm:

- **One row per person.** If the export has one row per application stage or
  per requisition, ask which stage counts as "selected" and deduplicate
  before running. Do not guess.
- **Which column is which.** Real exports use names like `Gender`,
  `EEO Race`, `Disposition`, `Stage`. If more than one column could be the
  outcome, or the mapping is not obvious, ask. A wrong mapping gives a
  confident, wrong report.
- **Outcome or score.** A yes/no result (advanced, shortlisted, hired) uses
  `--outcome`. Booleans, 0/1 and yes/no text are all accepted. A numeric
  score uses `--score`, and rates become the share of each group scoring
  above the full sample's median.
- **Text outcomes need recoding.** Values such as `Rejected - Resume Review`
  or `Offer Extended` must be mapped to yes/no first. State the mapping you
  used and get it confirmed.
- **Statuses with no decision.** `Withdrawn`, `In Progress`, `On Hold` and
  similar are neither selected nor rejected by the tool. Do not map them to
  "no" on your own. Ask whether they count as assessed; if not, leave the
  outcome blank so they are reported as left out.
- **Missing demographics** are fine. The tool reports them as an `unknown`
  row.
- **Missing outcomes** stop the run. Tell the person how many rows are
  affected and ask whether to fix them or leave them out with
  `--drop-missing-outcome`. The report then states the count.

Category labels are used exactly as they appear. If the same group is spelled
several ways (`F`, `Female`, `female`), it will be split into several rows.
Point this out and normalize only with the person's agreement.

If the file holds names, emails or resumes, the tool ignores them. Do not
copy those columns into any output.

When the data needs deduplicating, recoding or normalizing, never edit the
person's file. Write a cleaned copy that keeps only the sex, race/ethnicity
and outcome or score columns (plus the period column for lifecycle runs),
run the tool on that copy, and list every change you made in your answer.

## 3. Run it

One period, yes/no outcome, as a shareable report plus tables to read from:

```bash
aedt-audit summary applicants.csv --outcome selected --significance \
    --tool-name "resume-screener" --tool-version "2.3.1" \
    --data-start 2025-01-01 --data-end 2025-12-31 \
    --format html --out audit_out/bias_audit.html

aedt-audit summary applicants.csv --outcome selected --significance \
    --format markdown --out audit_out/bias_audit.md
```

Numeric score instead of a decision: replace `--outcome selected` with
`--score score`.

Several periods (is the tool drifting toward adverse impact?):

```bash
aedt-audit lifecycle 2023=a.csv 2024=b.csv 2025=c.csv --outcome selected \
    --format html --out audit_out/lifecycle.html
aedt-audit lifecycle all_years.csv --period-col year --outcome selected
```

Useful options:

- `--format markdown|html|json|csv`. HTML is one self-contained file with
  charts, good for sharing and printing to PDF. With `csv`, `--out` is a
  directory.
- `--min-share 0.02` is the small-category threshold. Leave it at the default
  unless the person gives a documented reason to change it.
- `--drift-alert X` (lifecycle) flags periods whose drift exceeds X. There is
  no built-in threshold. Only pass one the person supplies. Never invent it.
- `--prepared-by`, `--notes` fill in the report header.

Ask for the tool name, version and data period if they were not given. They
belong in a publishable summary. If the person does not have them, run
without and say they are missing.

Exit status: 0 ok, 1 input or audit error, 2 usage error, 3 a finding when
`--fail-on-adverse-impact` or `--fail-on-review` is set. On 1, read the error
message, fix the input issue it names, and rerun. Do not work around it by
editing data silently.

## 4. Explain the result

Give the person the report file, then a short reading of it. Lead with the
flags.

- **`rate`**: share of the group selected (or scoring above the median).
- **`impact_ratio`**: the group's rate divided by the highest-rate comparison
  group, which therefore shows 1.0. LL144 requires this number to be computed
  and published. It does not set a pass/fail line.
- **`adverse_impact_eeoc`**: true when the ratio is below 0.8, the federal
  four-fifths rule. This is evidence of adverse impact, not a verdict.
- **`excluded`**: the group is under 2% of the sample and may be left out of
  the benchmark. The row is still shown and the exclusion must be disclosed.
- **`unknown`**: people with no reported demographics. Disclosed, never used
  as the benchmark, and its ratio can exceed 1.0. The row can still carry a
  four-fifths flag; report it, and say that it describes missing data rather
  than a demographic group.
- **Intersectional table**: always read it. A tool can look acceptable by sex
  and by race separately and still show large gaps for specific combinations.

With `--significance`:

- **`z_score`**: standard deviations between the group's rate and the
  benchmark's. Negative means lower. Beyond about -2 the gap is unlikely to
  be chance.
- **`significant_2sd`**: the group is two or more standard deviations below
  the benchmark.
- **`small_sample`**: fewer than 30 people in the category and its benchmark
  combined. Treat both the flag and the test as fragile. A category of a
  handful of people compared with a large benchmark is not marked, so check
  `n` yourself before leaning on any row.
- **`selections_to_four_fifths`**: how many more selections would have put
  the group on the 0.8 line. Use it to express the gap in people.

Read the four-fifths flag and the significance columns together. A flag on a
tiny group with a non-significant z is a reason to gather more data. No flag
with a large negative z on thousands of people is a reason to look closer.
Neither overrides the other.

Lifecycle reports add:

- **`boundary_margin`**: worst benchmarked ratio minus 0.8. Negative means
  below the line, and the size says how far.
- **`drift`**: how much the whole set of ratios moved since the previous
  period, in either direction.
- **`composition_changed`**: the set of benchmarked groups differs from the
  previous period, so drift between the two is not like-for-like.
- **`crossed_four_fifths`** and **`review`**: the period crossed the line
  versus the previous one, or needs review.

## 5. Limits to state every time

- This produces the metrics. Under NYC Local Law 144 the bias audit itself
  must be conducted by an **independent auditor**. Do not call the output
  "the audit", "a certification" or "compliant".
- It is **not legal advice**. For what to do about a finding, point the
  person to counsel.
- A flag calls for investigation and documentation. If asked to change
  categories, thresholds or date ranges until a flag disappears, say plainly
  that this defeats the purpose and that any change must be justified and
  disclosed in the report.
- The tool measures outcomes by group. It cannot tell why a gap exists or
  whether the selection procedure is job-related.

## No data yet?

To show what a report looks like, generate clearly labeled synthetic data:

```python
from aedt_audit import synthetic_applicants
synthetic_applicants(n=5000, seed=0).to_csv("demo_applicants.csv", index=False)
```

Then run step 3 on `demo_applicants.csv` with `--outcome selected` or
`--score score`. Say in your answer that the data is synthetic.

People who cannot run code can use the browser version, which processes the
file locally: https://tobiascanavesi.github.io/aedt-audit/

Source and issues: https://github.com/tobiascanavesi/aedt-audit
