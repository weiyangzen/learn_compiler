# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfadd_d.c

## Purpose
Despite the filename, this file is a broader double-precision floating-point arithmetic regression test. It checks LSX double-lane add, multiply, subtract, and divide behavior using raw IEEE-754 bit patterns.

## Important APIs/Data Structures
- The file exercises `__lsx_vfadd_d`, `__lsx_vfmul_d`, `__lsx_vfsub_d`, and `__lsx_vfdiv_d`.
- `__m128d` is the active floating-point vector type under test.
- Results are verified with `ASSERTEQ_64`, treating outputs as exact 64-bit lane payloads.
- Inputs are written through integer casts, so the file can target zeros, infinities, NaNs, denormals, and arbitrary payloads without relying on C floating constants.

## Control Flow
- `main` is a long straight-line series of arithmetic cases grouped by operation.
- Each case initializes two `__m128d` vectors, calls one intrinsic, and compares the resulting bit pattern to the expected one.
- The grouping reveals that the file is really a bundle of arithmetic semantic checks, not just addition.

## Dependencies
- Depends on `lsxintrin.h` and `../simd_correctness_check.h`.
- Uses `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Validates LSX floating arithmetic intrinsic lowering for double-precision lanes inside GCC's LoongArch runtime testsuite.
- The raw-bit approach is especially valuable for backend changes that affect NaN propagation, sign handling, or exceptional-value behavior.

## Risks
- Exact floating bit-pattern expectations are fragile and require a precise understanding of the architecture's IEEE behavior.
- The filename under-describes the scope, so a maintainer searching only for multiply/subtract/divide tests might overlook this file.

## Test/Build Signals
- Requires LSX to compile and run.
- Runtime pass/fail is driven by `ASSERTEQ_64`.
- No `scan-assembler` directives are used; the file checks end-to-end floating semantics.
