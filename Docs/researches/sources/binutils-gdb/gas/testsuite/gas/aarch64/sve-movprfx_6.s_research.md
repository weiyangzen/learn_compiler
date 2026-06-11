# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_6.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_6.s`
Purpose: double-error case. A second `movprfx` opens before the first is consumed, and the second sequence then feeds an invalid consumer using `z2` as input. Study note: this file stresses assembler state management and multi-diagnostic behavior, not only single-rule failure.
