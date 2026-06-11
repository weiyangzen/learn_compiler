# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/interrupt-thread-group.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/interrupt-thread-group.c`
Multithreaded MI interrupt target creating four worker threads synchronized by a `pthread_barrier_t`, then sleeping in each thread. It provides a clear `all_threads_started` stop point and thread-group structure for async interrupt tests; the main risk is timing sensitivity, partially mitigated by the barrier.
