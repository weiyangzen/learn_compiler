# Research: sources/elfutils/tests/run-debuginfod-extraction.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-extraction.sh`
Purpose: end-to-end archive extraction/indexing test across RPM, tar.xz, and tar.bz2 sources. It starts debuginfod with `-F -R -Z ... --scan-checkpoint=1`, imports corpora, uses metrics to verify counts, optionally dumps SQLite, then computes expected source-reference totals by unpacking RPMs and inspecting DWARF line tables. Integration role is core archive ingestion coverage for debuginfod. Risks: broad environmental dependencies and metric-based synchronization make it one of the heavier integration tests.
