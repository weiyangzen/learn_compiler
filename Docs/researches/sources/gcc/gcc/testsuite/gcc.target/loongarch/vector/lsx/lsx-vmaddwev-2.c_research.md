# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmaddwev-2.c

## Purpose
This file is a GCC LSX target regression test for even-lane widening multiply-add intrinsics. It verifies that the compiler lowers four unsigned widening families correctly by feeding fixed 128-bit operands into the intrinsics and comparing the exact vector result against hand-written expected values. The file contains 33 `ASSERTEQ_64` checks across 382 lines.

## Important APIs/Data Structures
- `__m128i`: primary vector container for all tested inputs, outputs, and expected results.
- `__lsx_vmaddwev_h_bu`: inferred even-byte to halfword widening multiply-add with unsigned bytes.
- `__lsx_vmaddwev_w_hu`: inferred even-halfword to word widening multiply-add with unsigned halfwords.
- `__lsx_vmaddwev_d_wu`: inferred even-word to doubleword widening multiply-add with unsigned words.
- `__lsx_vmaddwev_q_du`: inferred even-doubleword to quad-lane style widening multiply-add with unsigned doublewords.
- `ASSERTEQ_64(__LINE__, expected, actual)`: harness macro from `simd_correctness_check.h` that validates the resulting 128-bit value lane-by-lane.
- Manual lane initialization through `*((unsigned long *)&__m128i_opX[n]) = ...`: the test treats each vector as two 64-bit chunks and writes raw bit patterns directly.

## Control Flow
`main` is a straight-line sequence with no loops or branches. Each test block follows the same pattern:
1. Write two 64-bit chunks into `op0`, `op1`, `op2`, and `result`.
2. Call one LSX intrinsic.
3. Compare actual and expected vectors with `ASSERTEQ_64`.

The file is organized by widening stage rather than by scenario. It starts with `__lsx_vmaddwev_h_bu`, then moves to `__lsx_vmaddwev_w_hu`, then `__lsx_vmaddwev_d_wu`, and ends with `__lsx_vmaddwev_q_du`. Within each stage it mixes zero operands, sign-looking bit patterns, large constants, and partial-lane activity to stress code generation.

## Dependencies
- `../simd_correctness_check.h` provides the assertion macro and likely the failure reporting used by the testsuite harness.
- `<lsxintrin.h>` provides LSX intrinsic declarations.
- The DejaGnu directive `/* { dg-options "-mlsx -w -fno-strict-aliasing" } */` forces LSX code generation, suppresses warnings, and disables strict-aliasing assumptions for this test style.

## Integration Points
This file integrates with the GCC testsuite as a compile-and-run LSX correctness check. It relies on:
- the LoongArch backend honoring `-mlsx`,
- the LSX intrinsic header mapping intrinsic calls to the intended backend builtins,
- the shared SIMD correctness header for pass/fail signaling,
- DejaGnu test discovery via the file location under `gcc.target/loongarch/vector/lsx`.

## Risks
- The direct pointer punning into `__m128i` lanes depends on the test being compiled with assumptions compatible with the local vector representation. `-fno-strict-aliasing` reduces one class of optimizer risk, but the test still assumes 64-bit chunk access works as intended.
- The file verifies only enumerated constants. It is strong for regression locking but weak for broader behavioral coverage.
- Suffix semantics such as `h_bu`, `w_hu`, `d_wu`, and `q_du` are inferred from intrinsic names; if backend naming or overload rules changed, the report interpretation would need revalidation.

## Test/Build Signals
- Positive signal: every case is an explicit oracle check, so one mismatch should fail the test with source line attribution.
- Build signal: successful compilation requires LSX intrinsic support and the LoongArch target option `-mlsx`.
- Coverage signal: the file covers four even-lane widening families and exercises zero, identity-like, and mixed-bit-pattern inputs, which is useful for catching codegen regressions in widening lane selection and unsigned operand treatment.
