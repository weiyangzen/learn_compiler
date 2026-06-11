# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabd.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vabd.s`
Acceptance test for vector absolute difference `vabd` over integer and floating element types, generated across many `q` combinations with predicated `t/e` examples. Its purpose is broad decode coverage for a ternary vector op; the useful study note is that both `.f16` and `.f32` are valid here, unlike several nearby MVE integer-only families.
