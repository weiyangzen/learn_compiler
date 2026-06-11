# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/pie_discard.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/pie_discard.s`
Purpose: Tests relocations to a text symbol from both kept and discardable sections in PIE-style content. Important symbols/config: `sym` in `.text`, `.dword sym` in `.data` and `.discard`. Integration/risk/study: linker must account for relocations in a discarded section without polluting output relocation state.
