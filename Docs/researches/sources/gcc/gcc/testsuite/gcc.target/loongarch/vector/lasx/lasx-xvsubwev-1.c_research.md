# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsubwev-1.c

## Purpose
This is a LASX runtime correctness test for the signed `xvsubwev` widening-subtract intrinsics. It checks even-lane subtraction paths from byte-to-half, half-to-word, word-to-doubleword, and doubleword-to-quadword by comparing exact bit patterns against handwritten expected results.

## Important APIs/Data Structures
- `__m256i`, `__m256`, and `__m256d` from `<lasxintrin.h>` are declared, although the integer vector form is the active data path.
- `ASSERTEQ_64` from `../simd_correctness_check.h` is the verification primitive.
- Intrinsics exercised include `__lasx_xvsubwev_h_b`, `__lasx_xvsubwev_w_h`, `__lasx_xvsubwev_d_w`, and `__lasx_xvsubwev_q_d`.

## Control Flow
- `main` allocates vector temporaries and many scalar scratch variables copied from the common LASX testcase template.
- Each testcase writes literal 64-bit chunks into `__m256i_op0`, `__m256i_op1`, and `__m256i_result`.
- The selected intrinsic is called, then `ASSERTEQ_64` validates the produced 256-bit value.
- The function returns `0` only if all comparisons succeed.

## Dependencies
- `<lasxintrin.h>` for LASX vector types and intrinsics.
- `../simd_correctness_check.h` for equality assertions and failure handling.
- `dg-options "-mlasx -w -fno-strict-aliasing"` to enable LASX and tolerate the pointer punning style used to seed vectors.

## Integration Points
- Runs in the GCC LoongArch target testsuite as an execute test.
- Validates the intrinsic interface and backend semantics for signed even-lane widening subtraction.
- Shares the same assertion harness pattern as other LASX intrinsic smoke tests in this directory.

## Risks
- The test depends on aliasing through `unsigned long *` into vector objects; `-fno-strict-aliasing` is required to keep that setup valid.
- Coverage is example-driven rather than exhaustive, so incorrect behavior outside the enumerated constants can still escape.
- Unused locals are intentionally tolerated via `-w`, which can hide cleanup regressions in the test body.

## Test/Build Signals
- `dg-options` enables LASX and suppresses warnings.
- Success signal is a zero exit status with no `ASSERTEQ_64` failure.
- The file is a runtime semantic check, not an assembly pattern test.
