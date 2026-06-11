# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/bp_in_thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/bp_in_thread.c`
Purpose: breakpoint-in-thread fixture with one permanently blocked worker and an active main loop. Important symbols: `cond_wait`, `noreturn`, `forever_pthread`, `break_me`; dependencies `pthread`, `nanosleep`. Integration role: one thread stays parked in `pthread_cond_wait` while main repeatedly hits a breakpoint anchor. Risk: no joins/cleanup because the process is intentionally endless.
