# Weekly GitHub Traffic Tracker

This document is a manual, evidence-based log of GitHub repository traffic. It is intended to help review portfolio visibility over time—not to identify visitors, infer recruiter interest, or measure job-search outcomes.

> **Data rule:** Record only figures visible in GitHub's own **Insights → Traffic** dashboard. Never estimate missing values. Keep the capture date and reporting window with every snapshot.

## 1. Tracking scope

The initial tracker covers these four repositories because baseline figures were available for them on 30 November 2026:

1. [Profile / CV](https://github.com/thnayem/thnayem)
2. [Network Engineering Portfolio](https://github.com/thnayem/network-engineering-portfolio)
3. [Enterprise IT Operations Portfolio](https://github.com/thnayem/enterprise-it-operations-portfolio)
4. [System & Server Virtualization Portfolio](https://github.com/thnayem/system-server-virtualization-portfolio)

The [Application & Web Design, Development & Deployment Portfolio](https://github.com/thnayem/app-web-design-development-deployment-portfolio) is not included in the baseline because no corresponding traffic figures were supplied for this snapshot. It can be added after its first dashboard capture; do not enter zeroes for unavailable data.

## 2. What the metrics mean

| Metric | What to record | What it does not prove |
|---|---|---|
| Views | Total repository page/content views in the displayed period | Number of people or meaningful reads |
| Unique visitors | GitHub's unique-visitor count for that repository and period | Identified people, recruiters, or global unique visitors |
| Clones | Total Git clone events shown by GitHub | Number of distinct people or genuine portfolio reviews |
| Unique cloners | GitHub's unique-cloner count for that repository and period | Verified individuals or employers |
| Popular content | Paths listed in the dashboard, with their displayed views/unique visitors | That a visitor read or understood the content |
| Referring sites | Referrer/source and counts shown by GitHub | Complete attribution or the visitor's identity |

**Important interpretation safeguards**

- Unique counts are repository-level. The same visitor or cloner may appear in more than one repository. Do not add these values and call the result global unique people.
- Traffic may include automated activity, scripts, bots, or repeat activity as defined by GitHub's reporting.
- A clone is not proof that a recruiter, employer, or any particular person reviewed the repository.
- A PDF path view does not prove that the file was downloaded successfully or read.
- Referrers may be absent or incomplete. Record only what the dashboard actually displays.
- Compare equivalent 14-day windows where possible. The dashboard is a rolling window, so consecutive weekly captures overlap.

## 3. Baseline snapshot — 30 November 2026

**Capture date:** 30 November 2026  
**Reporting window:** GitHub's preceding 14 days as displayed at capture time  
**Snapshot type:** Initial baseline; not a weekly change report  
**Source:** Repository **Insights → Traffic** dashboards; figures supplied for this baseline.

| Repository | Clones | Unique cloners | Views | Unique visitors |
|---|---:|---:|---:|---:|
| Network Engineering Portfolio | 3,049 | 687 | 52 | 10 |
| Enterprise IT Operations Portfolio | 498 | 199 | 9 | 6 |
| System & Server Virtualization Portfolio | 504 | 191 | 5 | 2 |
| Profile / CV repository | 402 | 149 | 15 | 3 |
| **Sum of repository totals** | **4,453** | **1,226** | **81** | **21** |

The final row is a simple sum of repository totals only. In particular, **1,226 unique cloners and 21 unique visitors are not global unique-person counts**.

### 3.1 Profile / CV repository — popular content

The following content-path figures were available for the baseline:

| Content / path | Views | Unique visitors |
|---|---:|---:|
| Overview | 9 | 3 |
| README | 3 | 1 |
| CV PDF | 1 | 1 |
| `/upload` | 1 | 1 |
| `/upload/main` | 1 | 1 |

A CV PDF path view is a traffic event only. It does not establish a completed download, a document read, or recruiter activity.

### 3.2 Network Engineering Portfolio — earlier dashboard detail

A separate 14-day dashboard observation was recorded on **29 November 2026**. It is retained here as historical context and must not be mixed into the 30 November baseline above.

| Metric | 29 November observation |
|---|---:|
| Clones | 2,018 |
| Unique cloners | 475 |
| Views | 26 |
| Unique visitors | 6 |

Content and source details noted in that earlier observation:

- Popular content included the repository overview, VLAN README/configuration material, Actions, case studies, and switching documentation.
- The `github.com` referrer was recorded as 4 views / 4 unique visitors.
- Detailed per-path values were not retained in the notes; do not infer or reconstruct them.

The difference between the 29 November observation and the 30 November baseline is **not a reliable one-day growth figure**: each is a rolling 14-day window, and the capture windows overlap.

### 3.3 Baseline observations

- Network Engineering had the highest recorded clone and view totals among the four repositories in this snapshot.
- Profile/CV had 15 views and 3 unique visitors; the CV PDF path had one recorded view.
- Clone activity was higher than page-view activity in all four repositories. This is a descriptive observation, not evidence of who cloned them or why.
- Popular-content and referrer detail was not available for every repository at baseline. Missing detail is intentionally left unreported.

## 4. Weekly capture procedure

Perform this procedure once a week, preferably on the same weekday and at a similar time.

1. Open each repository listed in **Tracking scope**.
2. Select **Insights → Traffic**.
3. Record the dashboard's displayed 14-day totals for views, unique visitors, clones, and unique cloners.
4. Record the dashboard's displayed popular content and referring sites, including counts where available.
5. Write down the capture date and exact start/end dates of the reporting window if displayed.
6. Save the snapshot below without overwriting previous snapshots.
7. Compare each repository with its own previous snapshot. Because the windows overlap, describe the difference as a change between captures—not as new activity during a non-overlapping week.

**Do not automate or fabricate values.** This log is a manual record because the figures must be read from the authenticated repository Traffic dashboard. If a future authenticated integration is introduced, document its permissions and data source before relying on it.

## 5. Weekly snapshot template

Copy this entire section for each new capture. Keep earlier entries unchanged.

### Snapshot: YYYY-MM-DD

**Captured on:** YYYY-MM-DD at HH:MM (timezone: UTC±HH:MM)  
**Reporting window:** YYYY-MM-DD to YYYY-MM-DD  
**Capture method:** GitHub → repository → Insights → Traffic  
**Captured by:** Repository owner

#### 5.1 Repository totals

| Repository | Clones | Unique cloners | Views | Unique visitors |
|---|---:|---:|---:|---:|
| Network Engineering Portfolio |  |  |  |  |
| Enterprise IT Operations Portfolio |  |  |  |  |
| System & Server Virtualization Portfolio |  |  |  |  |
| Profile / CV repository |  |  |  |  |
| **Sum of repository totals (not global unique)** |  |  |  |  |

#### 5.2 Popular content

Record the exact path/title and values shown by GitHub. Add or remove rows as needed.

| Repository | Content / path | Views | Unique visitors |
|---|---|---:|---:|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

#### 5.3 Referring sites

| Repository | Referring site / source | Views | Unique visitors |
|---|---|---:|---:|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

#### 5.4 Comparison with previous capture

| Repository | Metric | Previous capture | Current capture | Difference | Notes |
|---|---|---:|---:|---:|---|
| Network Engineering Portfolio | Views |  |  |  |  |
| Network Engineering Portfolio | Clones |  |  |  |  |
| Enterprise IT Operations Portfolio | Views |  |  |  |  |
| Enterprise IT Operations Portfolio | Clones |  |  |  |  |
| System & Server Virtualization Portfolio | Views |  |  |  |  |
| System & Server Virtualization Portfolio | Clones |  |  |  |  |
| Profile / CV repository | Views |  |  |  |  |
| Profile / CV repository | Clones |  |  |  |  |

For each row, calculate **Difference = Current capture − Previous capture**. A positive or negative difference compares two overlapping rolling windows; it is not an exact count of activity that occurred between capture dates.

#### 5.5 Weekly notes

- **Content receiving the most views:** 
- **Repository with the highest clone count:** 
- **Referrers shown by GitHub:** 
- **Notable documentation or portfolio updates during this period:** 
- **Data gaps / dashboard limitations:** 
- **Interpretation (avoid assumptions about visitor identity or intent):** 

## 6. Review checklist

- [ ] All four tracked repositories were checked.
- [ ] Capture date and reporting-window dates were recorded.
- [ ] Views and unique visitors were recorded separately.
- [ ] Clones and unique cloners were recorded separately.
- [ ] Popular content and referrers were copied only when displayed.
- [ ] Missing values were left blank or marked **Not shown**—never entered as zero without evidence.
- [ ] Previous snapshots were retained.
- [ ] Comparisons use the same metrics and equivalent rolling windows.
- [ ] Repository-level unique counts were not described as global unique people.
- [ ] No recruiter identity, hiring intent, or employment outcome was inferred from traffic.
- [ ] No private analytics, credentials, internal URLs, or company information were added.

## 7. Reporting language

Use neutral wording in portfolio updates, CV discussions, and interviews.

**Good:** “I maintain a periodic record of GitHub repository traffic to understand which public documentation receives views and clone activity.”

**Avoid:** “Recruiters viewed/downloaded my CV,” “687 people cloned my repository,” or “these numbers prove employer interest,” unless independently verified evidence supports the claim.

---

_Last updated: 30 November 2026._  
_This is a manually maintained public-portfolio analytics log. It contains repository-level aggregate figures only; no visitor identities or private company analytics are collected._
