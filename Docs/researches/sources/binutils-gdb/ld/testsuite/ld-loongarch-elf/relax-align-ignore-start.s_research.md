# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align-ignore-start.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align-ignore-start.s`
Purpose: Ensures `.align` at section start does not synthesize NOP fill or `R_LARCH_ALIGN`. Important symbols/config: sections `aaa`, `bbb`, `ccc` with different `.align` forms. Integration/risk/study: tests assembler/linker policy distinction between section alignment and in-section executable padding.
