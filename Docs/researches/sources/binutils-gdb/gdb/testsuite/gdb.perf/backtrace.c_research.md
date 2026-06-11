# Research: sources/binutils-gdb/gdb/testsuite/gdb.perf/backtrace.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/backtrace.c`
Performance workload for deep backtraces. `struct s` is large, `fun1` recurses until `BACKTRACE_DEPTH`, allocates another large local each frame, and calls `fun2` repeatedly at the bottom; `main` seeds the recursion. Depends on a build-time `BACKTRACE_DEPTH` macro. Study focus is stack depth and frame size, not algorithmic correctness.
