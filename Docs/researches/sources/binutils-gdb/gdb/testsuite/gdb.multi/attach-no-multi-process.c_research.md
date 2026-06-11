# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/attach-no-multi-process.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/attach-no-multi-process.c`
Attach target meant to be started outside GDB. `main` sets `alarm(10)` and spins in `usleep(1)` forever-ish. Depends on `<unistd.h>`. Integration role is validating attach behavior when multi-process support is unavailable or disabled.
