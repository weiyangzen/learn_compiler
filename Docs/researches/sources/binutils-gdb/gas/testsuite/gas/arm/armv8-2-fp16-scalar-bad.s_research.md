# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-scalar-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-scalar-bad.s`
Purpose: extensive negative test for ARMv8.2 FP16 scalar instructions. Important symbols/config: macros generating conditional forms, invalid `vldr.16` offsets, bad `vcvt` immediates, and illegal conditionalized FP16 scalar ops. Dependencies: FP16 scalar parser, immediate bounds, and condition-code restrictions in ARM/Thumb. Integration role: strong regression suite for new FP16 syntax validation. Risks/study: macros compactly encode many forbidden conditional combinations.
