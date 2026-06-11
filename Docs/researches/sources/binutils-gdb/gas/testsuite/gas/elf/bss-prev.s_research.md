# Research: sources/binutils-gdb/gas/testsuite/gas/elf/bss-prev.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/bss-prev.s`
Purpose: `.previous` behavior test when switching from `.text` to `.data` to `.bss`, then returning. The final `.byte 1` should land back in the prior section. Integration role: section-stack tracking for NOBITS sections.
