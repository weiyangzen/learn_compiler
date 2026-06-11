# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads2.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads2.c`
Purpose: verifies that a watchpoint created after threads already exist propagates to all of them. Important symbols/config: `NR_THREADS`, `X_INCR_COUNT`, mutex `x_mutex`, shared `x`, gate `test_ready`, `thread_started()`. Dependencies/role: each thread blocks until the harness sets `test_ready`, then increments `x` under a mutex with diagnostic `printf`s. Risks/study notes: `thread_started` is a pure breakpoint anchor so GDB knows all threads are live before arming the watchpoint.
