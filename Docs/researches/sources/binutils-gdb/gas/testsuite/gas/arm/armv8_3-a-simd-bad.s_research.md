# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-simd-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-simd-bad.s`
Purpose: negative complex-arithmetic SIMD test. Important symbols/config: invalid `vcadd/vcmla` type/angle combos, wrong scalar-lane sources, wrong register classes in ARM and Thumb. Dependencies: Armv8.3-A SIMD complex-op validator. Integration role: rejects unsupported element sizes, rotations, and lane sources. Risks/study: very focused on operand typing.
