# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vpcnt.c

## Purpose
This file tests LSX population-count intrinsics over byte, halfword, word, and doubleword lanes. It ensures GCC maps `__lsx_vpcnt_*` calls to per-lane bit-count behavior and preserves exact counts for zero, all-ones, sparse, and irregular patterns.

## Important APIs/data structures
- `__m128i` is the vector input/output type.
- `__lsx_vpcnt_b`, `__lsx_vpcnt_h`, `__lsx_vpcnt_w`, `__lsx_vpcnt_d` are the core APIs.
- `ASSERTEQ_64` validates vector results.
- There is one incidental scalar extraction call, `__lsx_vpickve2gr_hu`, whose result is assigned but not asserted.

## Control flow
The file uses a long straight-line `main`. Each block initializes one input vector, computes a popcount at a chosen lane width, and compares the produced vector against a literal expected result. The test intentionally revisits zero vectors multiple times and mixes in highly structured constants like `0xffff...`, `0x7f800000`, and alternating byte patterns to catch width-specific counting bugs.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU compile options `-mlsx -w -fno-strict-aliasing`

## Integration points
This is a target-specific runtime correctness test inside GCC's LoongArch LSX suite. It shares the same vector-construction and assertion harness as adjacent files and contributes coverage for a common data-parallel primitive that later vectorized code can depend on.

## Risks
- The unasserted `__lsx_vpickve2gr_hu` call looks like leftover scaffolding or an attempt to keep a scalar extraction path compiled; it does not strengthen correctness coverage.
- Expected values are manually encoded, so a mistaken manual popcount could mask an implementation bug.
- The test focuses on functional results, not instruction selection, scheduling, or optimization behavior.

## Test/build signals
- Positive signal: many runtime checks across all four `vpcnt` widths.
- Build signal: requires LSX intrinsic support and the common test harness.
- Gap: no assembler scan directives and no explicit optimization-level variation.
