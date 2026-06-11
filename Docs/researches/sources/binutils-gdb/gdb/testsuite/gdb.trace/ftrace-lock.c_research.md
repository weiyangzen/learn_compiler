# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/ftrace-lock.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/ftrace-lock.c`
Purpose: verifies that fast tracepoint collection is serialized across threads. Important symbols: overriding `gdb_agent_gdb_collect`, `fail`, static `mutex`, `FAST_TRACEPOINT_LABEL(set_point)`, `NUM_THREADS`. Dependencies/role: depends on `trace-common.h` and the in-process agent symbol lookup behavior; if two threads enter collection concurrently, `pthread_mutex_trylock` fails and `fail()` marks the test. Risks/study notes: `NUM_THREADS` must be defined by the harness.
