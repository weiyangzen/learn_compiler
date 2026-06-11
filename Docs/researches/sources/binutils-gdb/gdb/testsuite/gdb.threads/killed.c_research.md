# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/killed.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/killed.c`
Purpose: one thread kills the whole process with `SIGKILL`. Important symbols: global `pid`, `child_func` calling `kill(pid, SIGKILL)`, main infinite sleep. Integration role: exercises debugger response to abrupt whole-process death from inside a thread. Risk is intentional process termination.
