# Research: sources/binutils-gdb/gas/testsuite/gas/i386/dwarf2-line-4.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/dwarf2-line-4.s`
Purpose: companion positive case showing that `.loc` directives are fine when no `.debug_line` section is explicitly present. The file is otherwise structurally similar to `dwarf2-line-3.s`. Study note: the acceptance boundary is “manual non-empty `.debug_line` plus `.loc`”, not `.loc` alone.
