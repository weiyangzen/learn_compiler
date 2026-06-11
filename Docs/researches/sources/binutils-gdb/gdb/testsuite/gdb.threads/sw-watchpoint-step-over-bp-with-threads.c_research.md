# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/sw-watchpoint-step-over-bp-with-threads.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/sw-watchpoint-step-over-bp-with-threads.c`
Purpose: exercises stepping over a breakpoint while a software watchpoint on `watched_global` exists and another thread is running. Important symbols: `threads_started_barrier`, `thread_func`, `dummy`, `watched_global`, `gdb_watchdog(30)`. Dependencies/role: relies on `pthread_barrier_*` and the local `gdb_watchdog.h`; barrier ensures both threads are scheduled before the watched increment. Risks/study notes: test timing depends on the barrier and the exact instruction range between `break here start` and `break here end`.
