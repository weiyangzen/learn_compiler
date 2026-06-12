# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfsqrt_d.c

## Purpose
This file tests three related double-precision reciprocal/square-root operations: `__lsx_vfsqrt_d`, `__lsx_vfrsqrt_d`, and `__lsx_vfrecip_d`. It validates exact two-lane behavior for square root, reciprocal square root, and reciprocal on normal and exceptional inputs.

## Important APIs/Data Structures
- `__lsx_vfsqrt_d(__m128d)`: double-lane square root.
- `__lsx_vfrsqrt_d(__m128d)`: double-lane reciprocal square root estimate/operation.
- `__lsx_vfrecip_d(__m128d)`: double-lane reciprocal.
- `__m128d`: operand/result vector type.
- `ASSERTEQ_64(__LINE__, expected, actual)`: exact 64-bit lane comparison.
- Raw `unsigned long *` stores set precise IEEE-754 payloads.

## Control Flow
- The file is organized in three consecutive operation blocks: sqrt, reciprocal sqrt, then reciprocal.
- Each block contains explicit hand-written cases.
- For every case, the input vector and expected vector are initialized, the intrinsic is called, and the output is checked immediately.
- The function ends after all three families run.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC DejaGnu processing of `dg-options`.

## Integration Points
- Part of the LoongArch LSX target regression tests.
- Groups three mathematically related but backend-distinct intrinsic families in one source.
- The exact-payload outputs indicate the test is intended to catch codegen or semantic drift in exceptional-case handling, not merely approximate numerics.

## Risks
- The filename captures only `vfsqrt_d`, but reciprocal and reciprocal-square-root coverage are bundled here too.
- Some expected outputs look like implementation-specific approximation encodings, especially for reciprocal-style operations, so portability across semantics changes may be limited.
- Review is difficult because the cases are written as raw payloads rather than readable numeric expressions.

## Test/Build Signals
- Built with `-mlsx -w -fno-strict-aliasing`.
- Each case is validated with `ASSERTEQ_64` directly after invocation.
- Passing confirms acceptance and current expected behavior for the double sqrt/rsqrt/reciprocal LSX family in this file.
