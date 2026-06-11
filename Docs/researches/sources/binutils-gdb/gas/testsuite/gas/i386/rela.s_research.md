# Research: sources/binutils-gdb/gas/testsuite/gas/i386/rela.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/rela.s`
Creates explicit relocations with `.reloc l, BFD_RELOC_64, q` and `.reloc q, BFD_RELOC_32, l`; key symbols are `_start`, `l`, and `q`, with aligned `.data`; this integrates assembler-emitted relocation records with linker expectations and is reused by `ld`; risk is target-format sensitivity and relocation-size mismatches.
