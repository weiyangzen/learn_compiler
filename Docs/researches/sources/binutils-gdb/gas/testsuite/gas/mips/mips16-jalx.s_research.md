# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-jalx.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-jalx.s`
Single-purpose opcode test for `jalx external_label`. The `.p2align 4` is there to normalize section-end layout across targets; study note: this file isolates raw `jalx` emission without extra MIPS16 scaffolding.
