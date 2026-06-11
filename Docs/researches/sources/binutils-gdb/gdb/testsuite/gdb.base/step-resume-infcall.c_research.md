# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/step-resume-infcall.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-resume-infcall.c`
Purpose: test resuming/stepping after inferior calls with conditional breakpoints. `cond()` increments volatile `cond_hit`, `func()` returns `0` at a marked site, and `main` stores `func()` into `i` on a line that has another instruction afterward, then does extra dummy calls. Study note: the post-call instruction on the same line is intentional to test resume location selection.
