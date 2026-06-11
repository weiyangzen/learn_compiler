# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/hangout.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/hangout.c`
Attach/run target that prints argv then loops forever calling `hangout_loop` and `usleep(20)`. `alarm(30)` prevents permanent orphaning. Depends on `stdio` and `unistd`. Integration role is a persistent process with a callable loop symbol.
