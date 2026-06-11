# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-prologue.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-prologue.c`
Workload for prologue-analysis performance. Functions `f1` and `f2` differ in simplicity and argument complexity, with `f2` taking aggregate and FP arguments to generate more interesting prologues. No external dependencies. Study focus is debugger analysis cost when inserting breakpoints on functions needing prologue skipping.
