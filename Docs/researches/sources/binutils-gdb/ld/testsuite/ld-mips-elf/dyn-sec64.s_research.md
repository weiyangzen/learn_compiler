# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/dyn-sec64.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/dyn-sec64.s`
Purpose: Tests dynamic-section related relocations in a 64-bit MIPS input. Important symbols/config: `_init` with `%call16(bar)`, `_fini`, data pointer `foo: .dword bar`. Integration/risk/study: mixes init/fini sections with dynamic function/data references.
