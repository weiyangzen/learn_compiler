# Research: sources/binutils-gdb/ld/testsuite/ld-elf/textrel.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-elf/textrel.s`
Purpose: `.rodata` pointer `pfoo` initialized to symbol `foo` in the same read-only section. It intentionally forces a relocation against RO data, provoking textrel diagnostics in some modes.
