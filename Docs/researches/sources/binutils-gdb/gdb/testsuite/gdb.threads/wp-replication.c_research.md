# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/wp-replication.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/wp-replication.c`
Purpose: similar to `watchthreads2.c` but aimed specifically at hardware watchpoint replication across threads. Important symbols/config: `NR_THREADS`, `X_INCR_COUNT`, externally defined `NR_TRIGGERS_PER_THREAD`, `hw_watch_count`, `watched_data[]`, `can_terminate`. Dependencies/role: threads iterate watched slots while holding `data_mutex`, then spin until termination is allowed to avoid losing stop events during thread exit. Risks/study notes: requires harness-provided macros and GDB-injected `hw_watch_count`; serialisation is deliberate to make hit accounting stable.
