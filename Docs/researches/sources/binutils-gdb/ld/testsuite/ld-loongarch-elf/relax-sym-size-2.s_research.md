# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-sym-size-2.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-sym-size-2.s`
Purpose: Harder symbol-size case using explicit `R_LARCH_ALIGN` and `_start` as an alias to a local label. Important symbols/config: `.reloc ., R_LARCH_ALIGN, 60`, labels `1:`/`2:`, `.set _start, 1b`, computed `.size`. Integration/risk/study: tests that deleted alignment padding does not break alias-based symbol size accounting.
