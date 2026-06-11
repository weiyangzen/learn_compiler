# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/stop-all-on-exit.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/stop-all-on-exit.c`
Simple exit-after-delay inferior. Static `duration = 1` feeds `sleep(duration)` in `main`. Depends on `<unistd.h>`. Useful when tests need one inferior to exit and trigger “stop all” policy checks.
