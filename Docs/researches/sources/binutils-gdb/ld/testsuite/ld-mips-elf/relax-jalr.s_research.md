# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/relax-jalr.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/relax-jalr.s`
Contains multiple `jal __start` / `jal .Lstart` calls separated by padding. Used to test relaxation/jalr transformations and objdump output spacing. Risk: distance-sensitive relaxation outcomes.
