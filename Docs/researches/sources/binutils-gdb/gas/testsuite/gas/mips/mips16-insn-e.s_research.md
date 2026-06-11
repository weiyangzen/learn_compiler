# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-insn-e.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-insn-e.s`
Purpose: exhaustive suffix-`.e` instruction-form test for MIPS16, covering address-generation, branches, loads/stores, arithmetic, jumps, save/restore, conversion, mult/div, and 64-bit forms. Important feature is that each mnemonic is mapped to a conceptual encoding class via comments; risk is parser acceptance and correct selection of the “extended” form for a very large surface area.
