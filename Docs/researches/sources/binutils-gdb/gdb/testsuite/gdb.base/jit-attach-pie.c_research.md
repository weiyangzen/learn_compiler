# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/jit-attach-pie.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/jit-attach-pie.c`
Very small PIE+threaded process that includes `jit-protocol.h` but does not itself register JIT code. It starts a thread sleeping 60 seconds and joins it, giving attach tests a live multi-threaded PIE process; risk is only the deliberate delay.
