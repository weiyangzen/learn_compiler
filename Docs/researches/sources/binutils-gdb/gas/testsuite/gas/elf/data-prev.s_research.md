# Research: sources/binutils-gdb/gas/testsuite/gas/elf/data-prev.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/data-prev.s`
Purpose: `.previous` behavior after entering a custom alloc section then switching to `.data`. The final `.byte 1` should return to that prior custom section, not `.text`. Integration role: prior-section stack correctness.
