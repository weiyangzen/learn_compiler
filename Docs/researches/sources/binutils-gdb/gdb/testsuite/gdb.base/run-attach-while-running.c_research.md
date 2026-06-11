# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/run-attach-while-running.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/run-attach-while-running.c`
Purpose: attach-while-running fixture that optionally uses threads. Build requires `WITH_THREADS`; with threads enabled it uses `pthread_barrier_t`, `pthread_create`, and `assert` to synchronize a worker and the main thread before both sleep loops, with `all_started()` as a stop marker. Risk/study note: behavior differs materially with `WITH_THREADS`, so tests depend on compile-time configuration.
