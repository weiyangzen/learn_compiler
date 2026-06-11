# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmla-bad-1.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vcmla-bad-1.s`
Very small reject-list for `vcmla`, showing that rotation `#0` on both `.f16` and `.f32` is invalid in this specific context. It likely targets an encoding subset distinction between `vcadd` and `vcmla`.
