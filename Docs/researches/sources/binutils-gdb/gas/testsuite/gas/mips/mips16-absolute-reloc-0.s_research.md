# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-absolute-reloc-0.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-absolute-reloc-0.s`
Purpose: absolute-relocation test in MIPS16 mode using `li $16, 1f - .` followed by `addiu $4,$29,0x1234`. Important detail is that the expression is absolute, not symbolic PC-relative relocation; risk is incorrect treatment of `1f - .` as a branch-like offset.
