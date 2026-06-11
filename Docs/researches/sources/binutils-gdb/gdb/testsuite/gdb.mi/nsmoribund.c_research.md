# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/nsmoribund.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/nsmoribund.c`
Thread-heavy non-stop testcase for moribund-thread and SIGTRAP handling edges. Globals `THREADS`, `args`, and volatile `done` coordinate worker loops; the breakpoint is on `(*myp)++;`, and a short `usleep(100)` after `done` attempts to expose bad trap handling. Depends on heap allocation and pthread join behavior. Risk is deliberate data-race style access to shared state, acceptable here because only debug-stop behavior matters.
