# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/stale-infcall.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/stale-infcall.c`
Purpose: detect stale stack-memory effects after inferior calls that `longjmp`. `infcall()` longjmps out, `run1()` allocates half-size stack buffer, `run2()` allocates a full-size buffer and verifies it is zeroed against static `buf_zero`, and `main` sequences `setjmp`/`longjmp` cases to reach labeled pass/fail points. Study note: this targets debugger corruption of inferior stack frames across injected calls.
