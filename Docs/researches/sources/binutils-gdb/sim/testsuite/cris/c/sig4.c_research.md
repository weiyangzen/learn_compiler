# Research: sources/binutils-gdb/sim/testsuite/cris/c/sig4.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sig4.c`
Multi-thread abort-path test: spawns a busy-yielding pthread then calls `abort()`, expecting simulator output about exiting pid 42 due to signal 6. Integration role is threaded fatal-signal shutdown.
