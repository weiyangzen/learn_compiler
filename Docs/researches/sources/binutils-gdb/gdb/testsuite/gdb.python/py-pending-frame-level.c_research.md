# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-pending-frame-level.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-pending-frame-level.c`
Call-chain fixture for pending-frame unwinder level tests. `f3 -> f2 -> f1 -> f0` gives multiple stack levels with a breakpoint in `f0`; `noinline` helps preserve distinct frames.
