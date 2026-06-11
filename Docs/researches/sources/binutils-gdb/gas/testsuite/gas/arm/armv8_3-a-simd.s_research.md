# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-simd.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-simd.s`
Purpose: positive complex SIMD arithmetic coverage. Important symbols/config: `vcadd.f16/f32`, `vcmla.f16/f32` with full angle set and scalar-lane forms, in ARM and Thumb. Dependencies: Armv8.3-A complex-number SIMD encoders. Integration role: acceptance corpus complementing the previous bad file. Risks/study: angle values are the main field under test.
