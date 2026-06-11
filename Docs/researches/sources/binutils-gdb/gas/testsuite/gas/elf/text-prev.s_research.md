# Research: sources/binutils-gdb/gas/testsuite/gas/elf/text-prev.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/elf/text-prev.s`
Purpose: `.previous` behavior when switching from `.data` through a custom alloc section into `.text`, then back. The final `.byte 0` should land in the prior `.aux` section. Integration role: prior-section restoration with text sections.
