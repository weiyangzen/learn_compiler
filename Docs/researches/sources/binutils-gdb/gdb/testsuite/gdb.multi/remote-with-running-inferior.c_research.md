# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/remote-with-running-inferior.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/remote-with-running-inferior.c`
Remote target intended to stay active while GDB connects/manages inferiors. Global `global_var`, marker `breakpt`, and a 30-iteration loop of `sleep(1); breakpt();` give repeated deterministic stops. Depends on `<unistd.h>`. Integration role is testing remote operations while the inferior is already running.
