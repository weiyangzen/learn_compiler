# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/r_larch_32_elf64.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/r_larch_32_elf64.s`
Purpose: Simple 32-bit absolute relocation-in-ELF64 test. Important symbols/config: `x: .4byte x`. Integration/risk/study: forces an `R_LARCH_32` style self-reference and checks linker handling of width truncation/format rules.
