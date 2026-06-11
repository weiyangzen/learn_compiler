# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmp-bad-1.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmp-bad-1.s`
Negative comparison test for integer-style `vcmp`, with illegal condition-code families, wrong operand classes, unsupported sizes, and forbidden `sp` use. This file matters because `vcmp` condition-code legality depends on signedness/type, not just operand count.
