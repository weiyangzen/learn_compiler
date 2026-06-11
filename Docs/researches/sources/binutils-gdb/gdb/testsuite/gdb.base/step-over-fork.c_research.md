# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-fork.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-fork.c`
Purpose: repeated `fork`/`exit` stepping test. `main` forks three times, each child calls `exit(0)` at a marked site, and the parent eventually reaches `marker()`. Study note: repetition helps catch state leakage across multiple fork events.
