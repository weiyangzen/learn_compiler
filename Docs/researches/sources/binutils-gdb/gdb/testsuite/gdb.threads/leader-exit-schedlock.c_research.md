# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/leader-exit-schedlock.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/leader-exit-schedlock.c`
Purpose: leader-exit regression when scheduling lock is relevant and many workers remain. Important symbols: barrier `threads_started_barrier`, `NTHREADS`, worker `start` sleeping forever, main `return 0` breakpoint. Integration role: leader exits after ensuring all threads are running. Risk: relies on debugger handling surviving threads after leader exit.
