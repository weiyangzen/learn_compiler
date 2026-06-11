# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/fork-thread-pending.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/fork-thread-pending.c`
Purpose: mix many threads plus one forking thread to test pending events around fork and child thread creation. Important symbols: `NUMTHREADS`, `done`, barrier, `thread_forker`, child `start` asserting false. Integration role: all threads synchronize before one forks, the child creates a thread, and the parent releases others. Risk: intentionally abnormal child path and long timeout.
