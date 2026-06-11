# Research: sources/elfutils/tests/run-debuginfod-malformed.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-malformed.sh`
Purpose: ensures client cache cleaning does not delete unrelated malformed files/directories while still pruning valid stale cache entries. After indexing a stripped binary, it plants bogus cache entries, creates an old-format buildid directory, forces aggressive cleaning via `cache_clean_interval_s` and `max_unused_age_s`, then checks malformed files survive but the valid stale directory is removed. Integration role is client-cache hygiene and robustness against unexpected filesystem contents. Risks: uses mtime-based behavior and direct cache-path assumptions.
