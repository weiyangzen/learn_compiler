# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfmax_s.c

## Purpose
This file tests single-precision LASX min/max selection with `__lasx_xvfmax_s` and `__lasx_xvfmin_s`. It is broader than the double-width version and exercises more packed float lane combinations.

## Important APIs/data structures
- `__lasx_xvfmax_s(__m256, __m256)`: lane-wise floating maximum on single-precision lanes.
- `__lasx_xvfmin_s(__m256, __m256)`: lane-wise floating minimum on single-precision lanes.
- `__m256`: input/output packed float vector type.
- `ASSERTEQ_32`: exact lane comparator for 32-bit results.

## Control flow
`main` begins with a long `xvfmax_s` phase that checks zeros against small positives, finite payloads against zero, all-zero controls, and several mixed-lane arrangements where only one or two lanes should change. Later the file switches to `xvfmin_s` and repeats the pattern for minimum selection. The structure remains entirely linear and repetitive: set two vectors, set expected result, call intrinsic, assert.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu compile options enabling LASX and relaxing aliasing assumptions

## Integration points
This file covers the float-width compare/select path in the LoongArch LASX backend. Because single-precision vector compare/select logic can diverge from double precision in machine descriptions or instruction patterns, it is a necessary complement to `lasx-xvfmax_d.c`.

## Risks
- The large amount of raw-bit initialization makes the file difficult to audit semantically; understanding each case often requires decoding the float encodings by hand.
- Exact bit-level assertions are intentionally strict and may fail if backend handling of signed zero, NaN propagation, or compare ordering changes.
- The file is strong on lane-local selection checks but less explicit about documenting which special-value policy each case is targeting.

## Test/build signals
- Build signal: must compile under `-mlasx`.
- Runtime signal: both max and min paths are covered with `ASSERTEQ_32`.
- Coverage signal: the larger case count relative to the double-width file suggests this file acts as the main float-width regression net for LASX min/max behavior.
