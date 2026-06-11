# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-command-multiple-signals-pending.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-command-multiple-signals-pending.c`
Purpose: tests multiple pending signals on different threads. Important symbols: global `barrier`, `got_sigusr1`, `got_sigusr2`, per-signal handlers, `all_threads_started`, `all_threads_signalled`, `end`. Integration role: two worker threads are signaled separately after both reach their wait loop. Risk: barrier is reinitialized per thread-creation iteration, which is deliberate but non-obvious.
