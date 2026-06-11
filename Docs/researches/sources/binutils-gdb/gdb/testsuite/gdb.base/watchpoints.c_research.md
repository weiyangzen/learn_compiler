# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoints.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoints.c`
Smaller sibling to `watchpoint.c`, focused on multiple watchpoints that are added and removed in differing orders while loop variables change. `count`, `ival1`..`ival4` are repeatedly updated inside and outside a loop, providing predictable state transitions. It integrates as a slot-reuse/deletion regression target; risk is low.
