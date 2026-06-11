# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-sym-size-1.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-sym-size-1.s`
Purpose: Checks that symbol size metadata survives relaxation. Important symbols/config: `_start`, `bar`, `.size _start, . - _start`, `la.pcrel $a0, bar`. Integration/risk/study: relocation rewriting must not corrupt `_start` extent.
