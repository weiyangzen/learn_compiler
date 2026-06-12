# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vrndscaless-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vrndscaless-2.c` is a runtime GCC testsuite case that executes AVX-512 helpers and compares the intrinsic result against a scalar reference implementation to catch lowering, masking, or ABI regressions.

## Important APIs/data structures
Defined functions: compute_rndscaless, avx512f_test. Intrinsics/builtins under test: __builtin_floorf, __builtin_ceilf, _mm_set_ps, _mm_roundscale_ss, _mm_mask_roundscale_ss, _mm_maskz_roundscale_ss, _mm_roundscale_round_ss, _mm_mask_roundscale_round_ss, _mm_maskz_roundscale_round_ss. Preprocessor knobs shaping the test: SIZE. Runtime files typically pair union-backed vector storage with scalar arrays, mask typedefs, and helper macros so the same buffer can feed both intrinsic calls and scalar reference checks.

## Control flow
Execution follows the standard GCC runtime-test shape: initialize vector/scalar inputs, call the intrinsic variants under test, compute a scalar reference result, then `abort()` if any raw, masked, or mask-zero form diverges. This file contains 1 explicit loop(s) and 7 abort guard(s).

## Dependencies
Direct includes: <math.h>, "avx512f-check.h", "avx512f-mask-type.h". Required compiler options: -mavx512f -O2. Effective-target gates: /* { dg-require-effective-target avx512f } */. Local preprocessor definitions: SIZE.

## Integration points
It plugs into shared x86 testsuite helpers through local headers, so harness macros provide vector union types, mask helpers, default-fill values, and common `TEST`/`avx512f_test` entry points. It exercises backend builtin expansion for __builtin_floorf, __builtin_ceilf, _mm_set_ps, _mm_roundscale_ss, _mm_mask_roundscale_ss, and 4 more. Runtime variants also integrate with libc/process exit semantics by calling `abort()` on any mismatch.

## Risks
Approximate math tests use tolerance-based comparisons, so they can become noisy if hardware semantics, rounding defaults, or helper thresholds change.

## Test/build signals
Execution mode: /* { dg-do run } */. Build flags: -mavx512f -O2. Target prerequisites: /* { dg-require-effective-target avx512f } */. Runtime success signal: execution reaches the end without calling `abort()`.
