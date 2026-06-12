# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfmadd_d.c

## Purpose
Despite the filename, this file tests two related double-precision fused operations: `__lsx_vfmadd_d` and `__lsx_vfmsub_d`. Its role is to verify fused multiply-add and fused multiply-subtract semantics on two double lanes, including propagation of zeros, infinities, NaNs, sign bits, and odd bit-pattern inputs.

## Important APIs/Data Structures
- `__lsx_vfmadd_d(__m128d, __m128d, __m128d)`: fused multiply-add on double lanes.
- `__lsx_vfmsub_d(__m128d, __m128d, __m128d)`: fused multiply-subtract on double lanes.
- `__m128d`: input/output carrier for the floating-point vectors.
- `ASSERTEQ_64(__LINE__, expected, actual)`: verifies both lanes bitwise.
- Lane setup uses `unsigned long *` casts to inject exact 64-bit encodings.

## Control Flow
- `main` declares the common LSX test scaffold.
- The first block of cases targets `__lsx_vfmadd_d`.
- Later cases switch to `__lsx_vfmsub_d` without changing the overall pattern.
- Each case writes operands, writes the expected result, invokes the intrinsic, and checks immediately.
- No helper abstractions or loops are used; the file is a flat sequence of regression examples.

## Dependencies
- `../simd_correctness_check.h` for equality checking.
- `<lsxintrin.h>` for LSX fused arithmetic intrinsics.
- DejaGnu processing of `dg-options`.

## Integration Points
- Part of the GCC LoongArch LSX target regression corpus.
- Validates intrinsic parsing plus backend code generation for fused double-lane arithmetic.
- The bundled `vfmsub` coverage means this file acts as a small family test, not a single-op test.

## Risks
- The filename understates scope; anyone searching only for `vfmsub_d` behavior could miss this file.
- Expected outputs are entirely bit-pattern driven, which is necessary for NaN/sign behavior but hard to audit.
- Opaque operand encodings make it difficult to distinguish intended floating-point cases from stress/fuzz-style regression captures.
- As with similar files, strict-aliasing assumptions are intentionally bypassed.

## Test/Build Signals
- Compiled with `-mlsx -w -fno-strict-aliasing`.
- Immediate assertion after each intrinsic call gives strong localization for regressions.
- A pass confirms both `vfmadd` and `vfmsub` double intrinsics produce the backend/runtime bit patterns expected by the testsuite.
