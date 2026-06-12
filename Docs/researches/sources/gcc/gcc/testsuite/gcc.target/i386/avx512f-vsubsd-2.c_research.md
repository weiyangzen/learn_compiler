# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vsubsd-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vsubsd-2.c` is a runtime GCC testsuite case that executes AVX-512 helpers and compares the intrinsic result against a scalar reference implementation to catch lowering, masking, or ABI regressions.

## Important APIs/data structures
Defined functions: calc_sub, avx512f_test. Intrinsics/builtins under test: _mm_mask_sub_sd, _mm_maskz_sub_sd, _mm_sub_round_sd, _mm_mask_sub_round_sd, _mm_maskz_sub_round_sd. Vector and mask types referenced: union128d. Preprocessor knobs shaping the test: SIZE. Runtime files typically pair union-backed vector storage with scalar arrays, mask typedefs, and helper macros so the same buffer can feed both intrinsic calls and scalar reference checks.

## Control flow
Execution follows the standard GCC runtime-test shape: initialize vector/scalar inputs, call the intrinsic variants under test, compute a scalar reference result, then `abort()` if any raw, masked, or mask-zero form diverges. This file contains 2 explicit loop(s) and 5 abort guard(s).

## Dependencies
Direct includes: "avx512f-check.h", "avx512f-helper.h", "avx512f-mask-type.h". Required compiler options: -O2 -mavx512f. Effective-target gates: /* { dg-require-effective-target avx512f } */. Local preprocessor definitions: SIZE.

## Integration points
It plugs into shared x86 testsuite helpers through local headers, so harness macros provide vector union types, mask helpers, default-fill values, and common `TEST`/`avx512f_test` entry points. It exercises backend builtin expansion for _mm_mask_sub_sd, _mm_maskz_sub_sd, _mm_sub_round_sd, _mm_mask_sub_round_sd, _mm_maskz_sub_round_sd. Runtime variants also integrate with libc/process exit semantics by calling `abort()` on any mismatch.

## Risks
Approximate math tests use tolerance-based comparisons, so they can become noisy if hardware semantics, rounding defaults, or helper thresholds change.

## Test/build signals
Execution mode: /* { dg-do run } */. Build flags: -O2 -mavx512f. Target prerequisites: /* { dg-require-effective-target avx512f } */. Runtime success signal: execution reaches the end without calling `abort()`.
