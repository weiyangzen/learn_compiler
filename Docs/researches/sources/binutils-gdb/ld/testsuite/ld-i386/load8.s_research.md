# Research: sources/binutils-gdb/ld/testsuite/ld-i386/load8.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-i386/load8.s`
Purpose: hand-placed `R_386_GOT32X` relocations on instructions that must not be transformed (`adc`, `imul`, `test`, `xchg`). It is a negative test for overly aggressive GOT32X relaxation.
