# Research: sources/elfutils/tests/run-debuginfod-extraction-passive.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-extraction-passive.sh`
Purpose: tests passive debuginfod mode sharing an already-indexed SQLite database. One active server indexes tar archives; a second `--passive` server opens the same DB, exposes results, and is checked to have no scan/groom/traverse metrics or threads, yet still answers `debuginfod-find`. Integration role is read-only serving from a shared index. Risks: assumes shared-SQLite behavior and uses negative checks on metrics/thread names, which are formatting-sensitive.
