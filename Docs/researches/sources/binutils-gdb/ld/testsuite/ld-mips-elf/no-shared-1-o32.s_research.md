# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/no-shared-1-o32.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/no-shared-1-o32.s`
O32 analogue of the previous file, using `addiu` and `lw`/`.4byte` instead of 64-bit forms. Role is verifying non-shared GOT/call16 treatment under o32. Study width-specific relocation encodings.
