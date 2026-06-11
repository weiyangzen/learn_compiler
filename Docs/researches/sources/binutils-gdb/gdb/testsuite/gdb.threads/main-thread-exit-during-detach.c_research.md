# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/main-thread-exit-during-detach.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/main-thread-exit-during-detach.c`
Purpose: detach regression where the main thread can exit while another detached worker sits at a breakpoint. Important symbols: `dont_exit_just_yet`, `breakpt` spin site, detached `thread_worker`, `_exit(0)`. Integration role: GDB flips the shared flag to release either/both threads during detach. Risk: harness must manage `dont_exit_just_yet` correctly to avoid hanging.
