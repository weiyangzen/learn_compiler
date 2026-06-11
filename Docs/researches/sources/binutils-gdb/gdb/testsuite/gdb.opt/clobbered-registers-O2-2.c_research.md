# Research: sources/binutils-gdb/gdb/testsuite/gdb.opt/clobbered-registers-O2-2.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/clobbered-registers-O2-2.c`
Middle unit in a 3-file optimized-register test. `gen_movsd` calls external `start_sequence` and dereferences the returned pointer, encouraging register/value propagation across TU boundaries at `-O2`. No dependencies beyond the companion files. Study focus is debugger handling of clobbered or optimized-away register values.
