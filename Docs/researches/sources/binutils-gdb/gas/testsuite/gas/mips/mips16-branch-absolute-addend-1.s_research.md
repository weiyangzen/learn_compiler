# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute-addend-1.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-absolute-addend-1.s`
Purpose: MIPS16 absolute-branch test with addends, using `bar + 0x1234` where `bar` is defined up front as absolute `0x12345679`. Risk is absolute addend folding on branch targets.
