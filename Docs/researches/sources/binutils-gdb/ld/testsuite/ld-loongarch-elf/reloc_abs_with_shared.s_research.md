# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/reloc_abs_with_shared.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/reloc_abs_with_shared.s`
Purpose: Tests absolute relocations against data symbol `s` when linking shared. Important symbols/config: `%abs_hi20/%abs_lo12` sequence, `s` in `.data`. Integration/risk/study: absolute relocations in DSOs are usually constrained; this file exists to force that diagnostic or fallback path.
