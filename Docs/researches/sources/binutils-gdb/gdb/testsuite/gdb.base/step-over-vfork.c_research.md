# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-vfork.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-vfork.c`
Purpose: `vfork` variant of the step-over-fork test. `main` performs three `vfork()` calls, each child `_exit(0)`, with error handling on `-1`, then reaches `marker()`. Risk/study note: `vfork` has stronger parent/child execution constraints, so debugger stepping bugs here differ from ordinary `fork`.
