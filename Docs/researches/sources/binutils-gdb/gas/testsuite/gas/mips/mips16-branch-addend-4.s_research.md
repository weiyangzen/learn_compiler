# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-4.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-4.s`
Purpose: range-edge test for MIPS16 branch addends using `bar + 4 ± (0x7fff/0x8000 << 1)`, which sits on the legal displacement boundaries. Study note: this is specifically about upper/lower accepted limits for the branch addend after PC biasing.
