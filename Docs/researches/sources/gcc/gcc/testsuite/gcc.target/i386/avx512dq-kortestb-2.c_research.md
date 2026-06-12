# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-kortestb-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-kortestb-2.c` is a runtime verification case for avx512dq kortestb 2. It drives the AVX-512 intrinsic or transformation under `"-O2 -mavx512dq"` and compares the result against a scalar reference.

## Important APIs/Data Structures
- Defined functions: `avx512dq_test`.
- Intrinsics and builtins under test: `_kortest_mask8_u8`.

## Control Flow
The executable path enters `avx512dq_test` and then runs straight-line validation logic with small fixed-trip loops. Failure is reported through `abort()`, which matches normal GCC testsuite conventions.

## Dependencies
Included headers: `"avx512dq-check.h"`. Compile options: `"-O2 -mavx512dq"`. Effective-target requirements: `avx512dq`. Local testsuite helpers: `"avx512dq-check.h"`.

## Integration Points
The primary integration point is GCC's x86 frontend-to-backend path for AVX-512 builtins and intrinsics, especially how the i386 backend lowers them into specific EVEX instruction forms. The test also integrates with `<immintrin.h>` or `<x86intrin.h>` wrappers that map user-facing names such as `_kortest_mask8_u8` onto builtins. Runtime variants additionally integrate with shared testsuite helpers like `avx512f-helper.h`, `avx512-check.h`, or feature-specific check headers that provide union views, mask constants, and result comparators.

## Risks
These tests are sensitive to backend instruction selection and assembler pretty-printing, so legitimate refactors can break them without changing user-visible semantics. Runtime variants can also fail if scalar reference code diverges from hardware corner-case behavior around masking, saturation, rounding, or oversized shift counts.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -mavx512dq"`.
- `dg-require-effective-target`: `avx512dq`.
- No `dg-final` directives are present; success is defined by clean compilation or by reaching the end of the runtime test without `abort()`.
