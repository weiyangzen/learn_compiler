# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1a.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/compressed-plt-1a.s`
Purpose: Generates “compressed” call/branch/indirect references for the PLT matrix. Important symbols/config: `.set micromips` or `.set mips16`, macro `test_one` using `jal`, `bal`, `b`, `%call16`. Integration/risk/study: exercises ISA-mode-specific call relocation handling.
