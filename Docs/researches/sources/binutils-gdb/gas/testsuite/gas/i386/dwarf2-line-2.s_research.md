# Research: sources/binutils-gdb/gas/testsuite/gas/i386/dwarf2-line-2.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/dwarf2-line-2.s`
Purpose: tests that a non-empty user-provided `.debug_line` is still acceptable without `.loc` directives. It pairs a minimal function and `.debug_info` with an explicit line program. Risk: GAS must not over-constrain `.debug_line` ownership when line directives are absent.
