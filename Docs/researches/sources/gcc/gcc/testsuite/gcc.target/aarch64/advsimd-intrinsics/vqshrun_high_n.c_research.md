# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqshrun_high_n.c

## Purpose
Exercises `vqshrun_high_n*`, which non-rounding shift-right narrow signed inputs into unsigned outputs while preserving an existing unsigned low half. The file checks negative-input clamping, positive saturation, and ordinary mixed-signature narrowing behavior.

## Important APIs/data structures
- `vector1` supplies the preserved unsigned low half, `vector2` the signed wide lanes to narrow, and `vector_res` the combined output.
- `expected_neg`, `expected_max_sh1`, and `expected` are the three scenario tables used by the file.
- `TEST_VQSHRUN_HIGH_N*` wraps the three width families of the intrinsic.

## Control flow
1. `exec_vqshrun_high_n` starts with negative signed wide inputs and confirms the high half narrows to zero-clamped unsigned values while preserving the low half, using `expected_neg`.
2. It switches to maximum positive signed values, shifts by `1`, and checks `expected_max_sh1`.
3. It finishes with ordinary positive values and arbitrary shifts, checking `expected`.
4. `main` calls `exec_vqshrun_high_n`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.
- `dg-skip-if` excludes Arm 32-bit builds.

## Integration points
- Covers the high-half-preserving version of the signed-to-unsigned narrowing family.
- Serves as a non-rounded complement to `vqrshrun_high_n.c`, helping localize regressions to either rounding logic or signed-to-unsigned narrowing logic.

## Risks
- The preserved low-half operand means half the output can remain correct even if the narrowing half is broken.
- The file checks only one saturating positive case (`shift by 1`) rather than multiple threshold positions.
- Mixed signed/unsigned APIs are historically easy to mis-lower in compiler backends.

## Test/build signals
- `/* { dg-skip-if "" { arm*-*-* } } */` indicates the test is intended for AArch64 AdvSIMD.
- Passing requires exact matches in all three phases: negative clamping, positive saturation, and ordinary narrowing.
