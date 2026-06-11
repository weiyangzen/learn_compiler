# Research: sources/elfutils/tests/run-debuginfod-IXr.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-IXr.sh`
Purpose: tests debuginfod include/exclude regex behavior plus regex-groom cleanup on RPM/TAR archives. Important configuration: `base=10100`, `-X 'hello2' -I 'hello'` on first run, then `-r -X '.*' -F -R` on rerun; it waits on metrics like `scanned_files_total` and `groomed_total{decision="stale"}`. Integration role is server-side indexing policy enforcement and database cleanup under changed include/exclude rules. Risks: very environment-dependent, metric-name dependent, and conditionally changes expectations when zstd RPMs are unavailable.
