# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/jaloverflow-2.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jaloverflow-2.s`
Purpose: Confirms `jal` relocations against undefined weak symbols are not treated as overflow. Important symbols/config: weak `foo`, function `start`. Integration/risk/study: semantic nullability of weak undef should suppress hard overflow failure.
