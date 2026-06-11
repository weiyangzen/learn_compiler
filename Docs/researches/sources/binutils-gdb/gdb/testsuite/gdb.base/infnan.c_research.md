# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/infnan.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/infnan.c`
Initializes globals `a = 1.0/0.0`, `b = 0.0/0.0`, then computes `c = a + b`. Integration role is printing/handling of `inf` and `nan` values in GDB; risk is compiler diagnostics or constant-folding differences, though globals should still carry the special values.
