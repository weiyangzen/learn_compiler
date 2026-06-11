# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute-1.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute-1.s`
Purpose: MIPS16 absolute-branch test where `bar` is a predefined absolute symbol (`0x1235`). Important instructions are `b`, `bteqz`, `btnez`, `beqz`, and `bnez`; risk is absolute-target branch encoding rather than symbol relocation.
