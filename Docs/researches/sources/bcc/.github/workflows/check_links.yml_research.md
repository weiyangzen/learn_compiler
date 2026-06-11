# Research: sources/bcc/.github/workflows/check_links.yml

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/.github/workflows/check_links.yml`
- Purpose: scheduled/manual workflow invoking the broken-link checker and opening a GitHub issue when links fail.
- Important symbols/deps: installs Python 3.10 and `requests`, runs `.github/scripts/check_links.py`, then uses `actions/github-script@v6` to create an issue with the report.
- Integration/risk/study: issue creation depends on workflow outputs being correctly escaped; repeated failures can create duplicate issues because there is no deduplication logic.
