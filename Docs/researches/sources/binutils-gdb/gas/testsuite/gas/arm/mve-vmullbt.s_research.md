# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmullbt.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmullbt.s`
Positive widening multiply coverage for bottom/top halves over many integer/polynomial types, with helper macros to exclude illegal aliasing for `.s32/.u32`, plus predicated `b/t` forms. Study note: the destination-aware helper macros encode real architectural overlap constraints.
