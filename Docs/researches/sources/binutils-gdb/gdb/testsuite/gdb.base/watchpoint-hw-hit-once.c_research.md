# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw-hit-once.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw-hit-once.c`
Hardware-watchpoint regression target where `dummy` reads `watchee` once between “stub” lines. The comments explain why extra source lines are needed: GDB must not confuse already-current line PCs with new watchpoint hits or final-exit stops. Study note is the source-line choreography rather than the actual computation.
