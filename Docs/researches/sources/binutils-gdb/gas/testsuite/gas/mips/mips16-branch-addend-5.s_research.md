# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-5.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-branch-addend-5.s`
Purpose: out-of-range companion to `branch-addend-4.s`, using `0x8000<<1` and `0x8001<<1` to cross the expected legal bounds. Risk is silent truncation versus proper overflow diagnostics.
