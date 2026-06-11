# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-exit.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-exit.c`
Purpose: step-over behavior when children `_exit` while parent/child both hit markers. `main` forks twice: the first child exits immediately, the second child calls `marker()` then exits, while the parent also calls `marker()`. Study note: distinguishes stepping over fork/exit without conflating parent and child stop events.
