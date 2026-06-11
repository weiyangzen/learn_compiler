# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/so_syn.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/so_syn.c`
Shared object exporting `so_cputime()` and constructor `so_init()`, with internal worker `so_burncpu()` that loops for `testtime` and logs CPU/wall time. It depends on `stopwatch.h` provided by the main program’s link/export setup; integration-wise it is the DSO target for `callso`, and notable test quirks are the intentional `malloc(13)` leak and constructor side effect on load.
