# Research: sources/bpftrace/.github/workflows/issue-metrics.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/workflows/issue-metrics.yml`
- Purpose: Generates monthly issue/PR metrics summaries on demand.
- Important symbols/configuration: Computes last month date range with shell, runs `github-community-projects/issue-metrics@v3` twice, appends to step summary.
- Dependencies/integration: GitHub token-backed search queries.
- Risks and study notes: Pure project-ops workflow; date math assumes GNU `date`.
