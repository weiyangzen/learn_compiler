# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm3msg1-2.c

## Purpose
This runtime test validates the semantics of `_mm_sm3msg1_epi32` against a scalar reference implementation of the SM3 message schedule transformation.

## Important APIs/Data Structures
It uses `union128i_d` from `m128-check.h` via `sm3-check.h`, helper `p1`, reference routine `compute_sm3msg1`, and comparison helper `check_union128i_d`.

## Control Flow
`sm3_test` initializes three 128-bit vectors, calls `_mm_sm3msg1_epi32`, computes the expected output with `compute_sm3msg1`, and aborts on mismatch. `compute_sm3msg1` unpacks selected words from the three inputs, applies SM3's `P1` permutation and rotations, and fills a four-word result array.

## Dependencies
It includes `sm3-check.h`, `<x86intrin.h>`, and `<immintrin.h>`, relying on the shared runtime harness and x86 SM3 intrinsics.

## Integration Points
This is one of the semantic children of `sm3-check.h`. The harness's `main` handles CPU gating and execution.

## Risks
The scalar reference uses specific lane ordering conventions from the helper unions; an incorrect assumption there would cause a false failure. The test covers only one input vector set.

## Test/Build Signals
Success requires compilation with `-msm3`, host SM3 support, and runtime agreement between the intrinsic result and the scalar reference.
