# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-threads-interrupt.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-threads-interrupt.c`
Two-thread interrupt target with a barrier, worker sleep loops, and `all_threads_created()` as a synchronization point. It exists so MI can interrupt all threads in a live multithreaded inferior; barrier coordination reduces startup race noise.
