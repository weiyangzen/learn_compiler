# Research: sources/bcc/.github/scripts/check_links.py

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/.github/scripts/check_links.py`
- Purpose: scheduled CI helper that scans `LINKS.md` for Markdown links and reports broken ones.
- Important symbols/deps: uses `requests.head()` first, falls back to `get()` on HTTP errors, and writes structured outputs to `GITHUB_OUTPUT`; regex extracts `[text](url)` links.
- Integration/risk/study: network-dependent and inherently flaky; no domain-specific exemptions, retry policy, or rate-limit handling, so false positives are possible.
