# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-fp-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_3-a-fp-bad.s`
Purpose: negative `vjcvt` form validation. Important symbols/config: bad destination/register-type combinations and wrong suffixes. Dependencies: Armv8.3-A FP conversion instruction validator. Integration role: ensures assembler accepts only `vjcvt.s32.f64 sX,dY`. Risks/study: tightly scoped.
