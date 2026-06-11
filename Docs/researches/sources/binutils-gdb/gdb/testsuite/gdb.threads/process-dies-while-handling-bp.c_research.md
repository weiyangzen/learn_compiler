# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/process-dies-while-handling-bp.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/process-dies-while-handling-bp.c`
Purpose: process exits while many threads are repeatedly stepping over a breakpoint. Important symbols: `NTHREADS`, `barrier`, `zero` for conditional breakpointing, `thread_func`, short `usleep(100)` grace before return. Integration role: maximizes the chance GDB is mid-breakpoint handling when the process disappears. Risk: highly timing-sensitive.
