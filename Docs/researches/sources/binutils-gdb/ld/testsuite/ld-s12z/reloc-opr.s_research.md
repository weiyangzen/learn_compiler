# Research: sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-opr.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s12z/reloc-opr.s`
Purpose: tests `R_S12Z_OPR` by emitting a known byte sequence for `sub d5, xxx` and then attaching the relocation to the operand bytes with `.reloc .-3,R_S12Z_OPR,bar`. Integration role: focused coverage for operand-field relocation extraction/insertion. Risk: this is intentionally divorced from mnemonic parsing.
