# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-kill.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-kill.c`
Kill-handling target with stored `pid`, marker `initialized`, `alarm(10)`, and a tight infinite loop. Depends on `getpid`. Study note: the busy loop avoids syscalls after initialization, making kill timing more deterministic.
