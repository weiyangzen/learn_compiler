# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/killed-outside.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/killed-outside.c`
Stores its PID in global `pid`, calls `done()`, and exits. Integration role is giving GDB a process that an external actor can kill, while exposing PID through debug info.
