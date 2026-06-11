# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock-new-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock-new-thread.c`
Purpose: schedule-locking regression around newly created threads. Important symbols: compile-time `SCHEDLOCK`, `thread_func`, breakpoints at `pthread_create` and return 0. Integration role: same binary supports two expectations: with schedlock disabled the new thread may run; with it enabled main sleeps instead of joining. Risk: behavior is explicitly configuration-dependent.
