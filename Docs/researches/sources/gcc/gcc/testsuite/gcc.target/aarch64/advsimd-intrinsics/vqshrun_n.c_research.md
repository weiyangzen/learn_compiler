# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqshrun_n.c

## Purpose
Tests `vqshrun_n*`, the non-rounding signed-to-unsigned shift-right narrow intrinsics. It is a simpler counterpart to the high-half form and focuses on negative-input clamping, positive saturation, and standard narrowing of ordinary positive values.

## Important APIs/data structures
- `vector` is the signed wide input; `vector_res` is the unsigned narrowed output.
- Scenario tables are `expected_neg`, `expected_max_sh1`, and `expected`.
- `TEST_VQSHRUN_N*` wraps the three width-family intrinsics and stores narrow results with `vst1_u*`.

## Control flow
1. `exec_vqshrun_n` fills wide inputs with negative values, applies arbitrary right shifts, and checks `expected_neg` for zero-clamping.
2. It then fills inputs with maximum positive signed values, shifts by `1`, and checks `expected_max_sh1`.
3. Finally, it uses ordinary positive values and arbitrary shifts to check `expected`.
4. `main` calls `exec_vqshrun_n`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.

## Integration points
- Pairs with `vqshrun_high_n.c` by isolating the plain narrowing path without the preserved-low-half combine.
- Provides a non-rounded reference beside `vqrshrun_n.c`.

## Risks
- The test intentionally covers only a small number of shift counts.
- Signed-to-unsigned conversion bugs can be architecture-specific; this file assumes the shared harness is correctly configured for AArch64 Neon semantics.
- Since the expected tables are hand-maintained, they can drift if common input constants change elsewhere.

## Test/build signals
- No local `dg-*` directives are used.
- Exact runtime comparison against the three expected tables is the signal that compilation and lowering are correct.
