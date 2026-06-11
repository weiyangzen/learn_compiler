# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-while-stepping-over-bp-other-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-while-stepping-over-bp-other-thread.c`
Purpose: regression for signal delivery while stepping over a breakpoint in another thread. Important symbols: `args[2]`, barrier, `handler` sleeping briefly, `callme`, two child loops, wait-thread breakpoints, `pthread_kill(child_thread_2, SIGUSR1)`. Integration role: thread 2 and thread 3 provide distinct breakpoint regions, then a signal is forced into thread 2. Risk: ordering is intentionally subtle and timing-driven.
