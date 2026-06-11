# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/watch-nonstop.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/watch-nonstop.c`
Bare non-stop watchpoint target with global `global` and a long `sleep(60)`. Depends on `<unistd.h>`. Integration role is to keep an inferior alive while GDB manipulates watchpoints asynchronously.
