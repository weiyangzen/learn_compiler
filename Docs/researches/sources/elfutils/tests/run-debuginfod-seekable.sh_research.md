# Research: sources/elfutils/tests/run-debuginfod-seekable.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuginfod-seekable.sh`
- Purpose/integration: regression for seekable `.xz` archive extraction and fd cache behavior in debuginfod. It indexes RPM and DEB corpora with seekable archives, uses the `files` associative array to map build IDs to expected executable/debuginfo SHA-256s, and `check_all()` fetches each artifact twice to exercise both extraction and cache reuse.
- Risks/study notes: hard-codes metrics names such as `http_responses_total{result="seekable xz archive"}` and `archive fdcache`; failures may be text/metric-schema sensitive. The upgrade-path test mutates SQLite schema (`DROP TABLE buildids10_r_seekable`) only when `sqlite3` exists.
