# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-vfpclassss-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-vfpclassss-2.c` is a runtime verification case for avx512dq vfpclassss 2. It drives the AVX-512 intrinsic or transformation under `"-O2 -mavx512dq"` and compares the result against a scalar reference.

## Important APIs/Data Structures
- Defined functions: `check_fp_class_sp, CALC, TEST`.
- Preprocessor macros that shape the test or harness: `AVX512DQ, SIZE, __FPCLASSSS__`.
- Intrinsics and builtins under test: `_mm_fpclass_ss_mask, _mm_mask_fpclass_ss_mask, __builtin_finite`.

## Control Flow
The runtime path is split between a scalar `CALC` helper and a `TEST` driver. `TEST` initializes vector inputs, invokes one or more AVX-512 intrinsics, calls `CALC` to build the expected lane results, and aborts on any mismatch.

## Dependencies
Included headers: `"avx512f-helper.h", <math.h>, <limits.h>, <float.h>, "avx512f-mask-type.h"`. Compile options: `"-O2 -mavx512dq"`. Effective-target requirements: `avx512dq`. Local testsuite helpers: `"avx512f-helper.h", "avx512f-mask-type.h"`.

## Integration Points
The primary integration point is GCC's x86 frontend-to-backend path for AVX-512 builtins and intrinsics, especially how the i386 backend lowers them into specific EVEX instruction forms. The test also integrates with `<immintrin.h>` or `<x86intrin.h>` wrappers that map user-facing names such as `_mm_fpclass_ss_mask, _mm_mask_fpclass_ss_mask` onto builtins. Runtime variants additionally integrate with shared testsuite helpers like `avx512f-helper.h`, `avx512-check.h`, or feature-specific check headers that provide union views, mask constants, and result comparators.

## Risks
These tests are sensitive to backend instruction selection and assembler pretty-printing, so legitimate refactors can break them without changing user-visible semantics. Runtime variants can also fail if scalar reference code diverges from hardware corner-case behavior around masking, saturation, rounding, or oversized shift counts.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -mavx512dq"`.
- `dg-require-effective-target`: `avx512dq`.
- No `dg-final` directives are present; success is defined by clean compilation or by reaching the end of the runtime test without `abort()`.
