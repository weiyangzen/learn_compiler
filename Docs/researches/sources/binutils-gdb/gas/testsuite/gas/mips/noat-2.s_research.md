# Research: sources/binutils-gdb/gas/testsuite/gas/mips/noat-2.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/noat-2.s`
Negative/edge test for `lw $27, 0x8000($27)` under `noat`. Since the offset exceeds signed 16-bit range, the risk is illegal macro expansion that would need `$at`.
