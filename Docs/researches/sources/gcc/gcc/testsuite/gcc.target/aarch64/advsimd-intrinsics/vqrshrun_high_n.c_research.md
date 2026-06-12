# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrshrun_high_n.c

## Purpose
Tests `vqrshrun_high_n*`, which rounded-shift-right narrow signed inputs into unsigned outputs and place the narrowed result in the high half of a wider unsigned destination vector. The file emphasizes negative-input clamping to zero and positive-input saturation boundaries.

## Important APIs/data structures
- `vector1` is the preserved unsigned low half, `vector2` is the signed wide input, and `vector_res` is the combined unsigned result.
- Scenario tables include `expected_neg`, `expected_max_sh1`, `expected_max_shmax`, `expected_min_shmax`, and `expected` for normal values.
- `TEST_VQRSHRUN_HIGH_N*` wraps the six signed-to-unsigned high-narrow overloads.

## Control flow
1. `exec_vqrshrun_high_n` initializes negative signed wide inputs and unsigned low halves, then checks that narrowing saturates toward zero where required via `expected_neg`.
2. It switches to maximum positive inputs and tests shift-by-1 saturation behavior with `expected_max_sh1`.
3. It repeats with maximum shift counts and checks `expected_max_shmax`.
4. It then uses minimum signed inputs with maximum shifts to confirm zero-clamping in the high half via `expected_min_shmax`.
5. Finally, it loads ordinary positive values and checks the non-saturating path using `expected`.
6. `main` calls `exec_vqrshrun_high_n`.

## Dependencies
- `<arm_neon.h>`, `arm-neon-ref.h`, and `compute-ref-data.h`.
- `dg-skip-if` excludes Arm 32-bit targets.

## Integration points
- Covers a mixed-signature intrinsic family where GCC must preserve a low unsigned half while narrowing signed wide operands into unsigned lanes.
- Sits alongside the non-high and non-rounded variants to validate all overload families of signed-to-unsigned narrowing.

## Risks
- Because the low half is preserved, failures can come from either the narrowing half or the combine step.
- The file relies on a small number of representative constants rather than a generated reference function.
- Signed minimum-value handling is a common compiler/codegen corner case, so this test is sensitive to backend lowering details.

## Test/build signals
- `/* { dg-skip-if "" { arm*-*-* } } */` marks it as AArch64-specific.
- Passing means each scenario’s high-half narrowing and low-half preservation match the expected combined vectors exactly.
