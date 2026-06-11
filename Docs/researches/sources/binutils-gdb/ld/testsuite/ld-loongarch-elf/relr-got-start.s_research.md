# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-got-start.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relr-got-start.s`
Purpose: Minimal GOT-based start-symbol reference for RELR/GOT interaction. Important symbols/config: `_start`, explicit `%got_pc_hi20/%got_pc_lo12` sequence to `_start`. Integration/risk/study: checks that self-GOT entries are formed and classified correctly.
