# Research: sources/binutils-gdb/gas/testsuite/gas/m68hc11/insns.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68hc11/insns.s`
Purpose: mixed executable-style 68HC11 sample plus relocation/addressing coverage. Important symbols/config: `_start`, `Loop`, `Stop`, `test2`, page-zero symbols `ZD1/ZD2`, `%lo/%hi/%page/%addr` modifiers, and stack space in `.bss`. Dependencies/integration: validates instruction parsing, addressing modes, symbol modifiers, and linker-relax-friendly relocations. Risks/study notes: more integration-like than the pure catalogs.
