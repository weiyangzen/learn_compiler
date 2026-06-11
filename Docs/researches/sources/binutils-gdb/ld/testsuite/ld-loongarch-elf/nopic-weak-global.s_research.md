# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-weak-global.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/nopic-weak-global.s`
Purpose: Variant of the nonlocal test where `g_nopic` is declared weak and undefined in this file. Important symbols/config: `main`, `.weak g_nopic`, GOT-based loads, PLT `printf`/`abort`. Integration/risk/study: exercises weak-undefined data resolution under the same access sequence as `nopic-global.s`; watch how weak binding changes relocation treatment without changing code shape much.
