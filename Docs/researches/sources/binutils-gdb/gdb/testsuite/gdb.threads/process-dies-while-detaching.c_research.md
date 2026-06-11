# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/process-dies-while-detaching.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/process-dies-while-detaching.c`
Purpose: stress GDB detaching from a highly threaded process that exits immediately. Important symbols: `start_threads_barrier`, `NTHREADS`, `globalvar`, `mypid`, `thread_function` doing `_exit(0)`, optional `MULTIPROCESS` parent wait wrapper. Integration role: many threads synchronize so exit hits while GDB may still be detaching thread-by-thread. Risk: intentional abrupt exit and multiprocess variation via macro.
