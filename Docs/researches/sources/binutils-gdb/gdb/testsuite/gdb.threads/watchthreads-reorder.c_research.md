# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads-reorder.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads-reorder.c`
Purpose: Linux-specific read-watchpoint reordering test that deliberately SIGSTOPs the tracing GDB and inspects `/proc` states. Important symbols: per-thread TIDs/conds/mutexes, `timed_mutex_lock`, `proc_string`, `state_wait`, `cleanup`, `thread1_rwatch`, `thread2_rwatch`. Dependencies/role: depends on Linux `/proc`, `gettid`, tracing-stop state strings, and watchpoint side effects from reading volatile globals. Risks/study notes: highly OS- and scheduler-dependent; designed to fail loudly on timeouts rather than hang.
