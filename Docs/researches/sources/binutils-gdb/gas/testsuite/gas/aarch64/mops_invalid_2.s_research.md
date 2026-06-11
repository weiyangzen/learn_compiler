# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/mops_invalid_2.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/mops_invalid_2.s`
Negative/diagnostic MOPS sequence test mixed with SVE instructions and section switches. It checks operand consistency across PME triplets, that unrelated instructions/section breaks terminate sequences, and that `movprfx` interaction is diagnosed correctly.
