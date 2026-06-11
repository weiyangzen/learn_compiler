# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-absolute-reloc-2.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-absolute-reloc-2.s`
Purpose: broad MIPS16 absolute-expression test across many opcodes (`addiu`, `cmpi`, loads/stores, `li`, shifts, `slti*`). Important symbol is absolute `bar`; risk is inconsistent operand-class treatment for absolute values across compact MIPS16 instruction families.
