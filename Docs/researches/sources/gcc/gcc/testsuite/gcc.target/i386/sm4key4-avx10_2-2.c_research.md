# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sm4key4-avx10_2-2.c

## Purpose
This runtime test validates the 512-bit AVX10.2 SM4 key-schedule intrinsic `_mm512_sm4key4_epi32` against the shared scalar reference model.

## Important APIs/Data Structures
It defines `AVX10_2` before including `sm4-check.h`, declares `char key;`, instantiates `SM4_FUNC(key)`, and runs `SM4_AVX10_SIMULATE(key)`.

## Control Flow
`sm4_avx10_test` expands the 512-bit simulation macro, which prepares ZMM-sized inputs, calls `_mm512_sm4key4_epi32`, computes the expected 16-word result, and aborts if `check_union512i_d` reports a mismatch. The harness `main` additionally requires `__builtin_cpu_supports("avx10.2")`.

## Dependencies
It depends on `sm4-check.h`, AVX10.2 target support, and the shared vector comparison helpers from `m512-check.h`.

## Integration Points
This file is the AVX10.2 semantic specialization of `sm4key4-2.c`, reusing the same macro-generated scalar algorithm but a wider execution path.

## Risks
As with the non-AVX10 variant, most behavior is hidden in macros. The test is also vulnerable to host feature-detection mismatches if AVX10.2 reporting changes.

## Test/Build Signals
Success is runtime completion on hardware supporting both SM4 and AVX10.2, with no abort.
