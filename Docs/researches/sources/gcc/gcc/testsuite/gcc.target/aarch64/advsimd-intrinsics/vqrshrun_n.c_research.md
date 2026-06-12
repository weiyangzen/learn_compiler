# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrshrun_n.c

## Purpose
Exercises `vqrshrun_n*`, the rounded shift-right narrow intrinsics that convert signed wide lanes into unsigned narrow lanes. It verifies zero-clamping for negative inputs, saturation for large positive inputs, and ordinary narrowing for non-edge inputs.

## Important APIs/data structures
- `vector` is the signed wide input and `vector_res` the unsigned narrowed output.
- `expected_neg`, `expected_max_sh1`, `expected_max_shmax`, `expected_min_shmax`, and `expected` model the test’s major scenarios.
- `TEST_VQRSHRUN_N*` expands to the three scalar-width intrinsic families and resets cumulative saturation before each call.

## Control flow
1. `exec_vqrshrun_n` starts with negative wide inputs and arbitrary shifts, confirming all outputs clamp to zero via `expected_neg`.
2. It switches to maximum positive signed values and checks shift-by-1 behavior with `expected_max_sh1`.
3. It uses full-width shifts to force boundary saturation and checks `expected_max_shmax`.
4. It then supplies minimum signed values with full-width shifts to verify lower-bound clamping with `expected_min_shmax`.
5. It finishes with ordinary positive values and arbitrary shifts, checking `expected`.
6. `main` calls `exec_vqrshrun_n`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.

## Integration points
- Covers the plain counterpart to `vqrshrun_high_n.c`, isolating the signed-to-unsigned narrowing path without the preserved-low-half operand.
- Uses the shared testsuite saturation helper to make backend and architectural side effects observable.

## Risks
- The 64-bit wide input case narrows into 32-bit outputs, so mistakes in constant typing or host formatting could be misleading if the harness changes.
- This file does not independently compute reference values; it depends on manually curated expected tables.
- It checks representative shift counts, not the full domain.

## Test/build signals
- There are no local `dg-*` directives.
- The file is considered passing only if all three width families match the expected vectors across all five scenarios.
