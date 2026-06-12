# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqshlu_n.c

## Purpose
Validates `vqshlu_n*` and `vqshluq_n*`, which shift signed inputs left and reinterpret the result as unsigned with saturation. The file is targeted at three behaviors: negative-input clamping to zero, positive-input saturation, and ordinary non-saturating signed-to-unsigned shifts.

## Important APIs/data structures
- Scenario tables are split into `expected_neg`, `expected_sh1`, `expected_sh2`, and `expected`.
- `TEST_VQSHLU_N*` wraps the signed-input/unsigned-output immediate-shift intrinsics for all widths and vector sizes.
- `DECL_VARIABLE_ALL_VARIANTS` is used even though only signed inputs and unsigned outputs are semantically relevant, letting the file reuse the common result plumbing.

## Control flow
1. `exec_vqshlu_n` fills all signed input vectors with negative values and checks that shifting produces zero-clamped unsigned outputs via `expected_neg`.
2. It replaces the inputs with maximum positive signed values, tests shift-by-1 behavior with `expected_sh1`, then shift-by-2 behavior with `expected_sh2`.
3. It finally uses small positive signed values with width-specific arbitrary shifts and checks ordinary outputs against `expected`.
4. `main` calls `exec_vqshlu_n`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.

## Integration points
- Covers a mixed-signature intrinsic family where GCC must convert signed sources into unsigned destination types while preserving saturating semantics.
- Complements the pure signed/unsigned `vqshl_n` tests by checking signed-to-unsigned conversion behavior.

## Risks
- Negative-input cases are especially sensitive to backend sign handling; mis-lowered sign extension would show up here.
- The file does not include variable-shift forms, so it is not sufficient by itself to cover all `vqshlu` lowering paths.
- Expected arrays are hard-coded rather than generated from a reference implementation.

## Test/build signals
- No explicit `dg-*` directives are present.
- A pass requires exact matches for all widths and both vector sizes in the negative-input, shift-by-1, shift-by-2, and ordinary cases.
