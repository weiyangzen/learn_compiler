# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/jal-global-overflow.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jal-global-overflow.s`
Purpose: Tests `jal` relocation overflow and symbol classification for global entries/alternate entry points. Important symbols/config: `foo`, `afoo`, `bar`, `abar`, `.org` spacing, `jal symbol-8`. Integration/risk/study: crafted layout makes some targets out of range; global/aent variants matter to diagnostics.
