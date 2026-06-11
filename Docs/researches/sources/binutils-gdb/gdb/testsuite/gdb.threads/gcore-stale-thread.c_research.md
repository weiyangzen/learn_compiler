# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/gcore-stale-thread.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/gcore-stale-thread.c`
Purpose: creates a stale/non-leader thread situation for `gcore` testing after the main thread exits. Important symbols: `main_thread`, worker `start` joins leader then returns at `break-here`, main does `pthread_exit`. Integration role: core capture should cope with the leader gone. Risk: depends on runtime allowing join on exited leader thread.
