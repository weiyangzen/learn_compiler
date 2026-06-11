# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/leader-exit.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/leader-exit.c`
Purpose: classic leader-exit test. Important symbols: `main_thread`, worker `start` joins leader then sleeps at `break-here`, main does `pthread_exit`. Integration role: validates debugger stability after the thread-group leader disappears. Risk: timing around join and post-leader sleep is deliberate.
