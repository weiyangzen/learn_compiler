# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-delivered-right-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-delivered-right-thread.c`
Purpose: ensures a signal delivered with `pthread_kill` is attributed to the intended thread. Important symbols: barrier, empty `handler`, two identical worker loops, `pthread_kill(child_thread[0], SIGUSR1)`. Integration role: both threads are alive and equivalent except for target selection. Risk: workers never terminate without debugger interference.
