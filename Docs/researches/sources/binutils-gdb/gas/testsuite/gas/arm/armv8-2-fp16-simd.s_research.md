# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-simd.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-simd.s`
Purpose: positive ARMv8.2 FP16 SIMD/Neon coverage. Important symbols/config: many macros covering dyadic ops, abs/neg, compares, add/sub, `vfma/vfms`, vrint, reciprocal, step, conversion, scalar-lane multiply/mac. Dependencies: Neon FP16 vector/scalar-by-lane encoders. Integration role: comprehensive acceptance corpus for FP16 SIMD support. Risks/study: macro taxonomy mirrors encoding classes; reading macros is most efficient.
