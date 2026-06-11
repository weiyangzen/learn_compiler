# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-scalar-vmul-it.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-scalar-vmul-it.s`
Thumb IT-block acceptance test for scalar `vmullt` forms on `s` and `d` registers under `itt lt`. It verifies that these scalar VMUL-family mnemonics coexist correctly with classic IT conditioning, a corner where MVE/VFP parser paths can collide.
