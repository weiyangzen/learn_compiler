# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmullbt-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmullbt-bad.s`
Negative widening multiply bottom/top test rejecting bad result widths, unsupported float types, destructive aliasing in `.s32`, and illegal predication. This file is important because `vmullb/vmullt` have stricter destination/source overlap rules than ordinary ternary vector ops.
