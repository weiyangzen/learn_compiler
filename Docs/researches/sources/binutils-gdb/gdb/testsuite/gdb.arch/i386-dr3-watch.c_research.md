# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-dr3-watch.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-dr3-watch.c`
Purpose: data-layout test for watchpoints/debug register slot handling. Globals `i1`..`i4` are separated by 32-byte gaps to give distinct addresses, and `trigger` writes them in order. Integration role is likely to let GDB place hardware watchpoints and observe which write fires; risk is low, but the exact object layout is part of the test contract.
