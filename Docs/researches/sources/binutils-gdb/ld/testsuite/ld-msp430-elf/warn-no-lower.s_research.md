# Research: sources/binutils-gdb/ld/testsuite/ld-msp430-elf/warn-no-lower.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/warn-no-lower.s`
Program with `.rodata` string pointer stored in `.data` object `foo`, then `main` mutates `foo`. Role is likely warning coverage when sections cannot be lowered to lower memory. Risk/study: addressability constraints for rodata/data.
