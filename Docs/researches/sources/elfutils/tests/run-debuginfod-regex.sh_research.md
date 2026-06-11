# Research: sources/elfutils/tests/run-debuginfod-regex.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-regex.sh`
Purpose: regression for `--regex-groom` include/exclude behavior on an existing database backup. It first populates a DB with one indexed program/debug pair, then restarts debuginfod on the backup with `--regex-groom --include="^$" --exclude=".*"` and verifies groom metrics drop all tracked file/archive/buildid counts to zero. Integration role is database pruning driven by regex policy rather than live rescans. Risk: assertions are entirely metric-based and assume a specific internal statistic naming scheme.
