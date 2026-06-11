# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/async.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/async.c`
Purpose: async/non-stop thread test with two worker loops. Important symbols: `NUM`, `threads_started_barrier`, `thread_function`, `all_started`; dependencies `pthread`, `usleep`, `sleep`. Integration role: all threads synchronize before endless looping so GDB can interrupt/inspect them consistently. Risk: no error checking on `pthread_create`.
