# Research: sources/elfutils/tests/run-debuginfod-archive-test.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-archive-test.sh`
Purpose: basic archive-serving test for RPM-backed source retrieval via debuginfod. It starts a server on `R`, imports RPM corpora, waits for scan completion, then runs `archive_test` for known buildids/path pairs across Fedora/RHEL variants. Integration role is the simplest positive-path archive extraction regression. Risks: expectations vary with zstd support and use fixed buildids/path canonicalization cases.
