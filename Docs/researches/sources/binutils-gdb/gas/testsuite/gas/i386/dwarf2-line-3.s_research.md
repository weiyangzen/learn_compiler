# Research: sources/binutils-gdb/gas/testsuite/gas/i386/dwarf2-line-3.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/dwarf2-line-3.s`
Purpose: negative policy test: using `.loc` directives while also providing a non-empty `.debug_line` section manually. The explicit `.byte 0x1` payload makes the section non-empty, so the assembler should reject or diagnose the conflict. Integration role is preventing double ownership of line info generation.
