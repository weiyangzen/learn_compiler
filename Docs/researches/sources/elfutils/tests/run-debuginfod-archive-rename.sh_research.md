# Research: sources/elfutils/tests/run-debuginfod-archive-rename.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-archive-rename.sh`
Purpose: regression for renamed archive paths, ensuring repeated rescans do not leave unusable duplicate entries when files move. It loads RPMs, forces groom to drop fd cache, repeatedly renames `rhel7` directories with `mv`, rescans, then performs `archive_test` lookups and greps logs for relevant buildids/errors. Integration role is robustness of path-keyed archive records under filesystem renames. Risk: timing-sensitive by nature and relies on log inspection more than explicit DB checks.
