# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqshl_n.c

## Purpose
Tests `vqshl_n*` and `vqshlq_n*`, the immediate-count saturating left-shift intrinsics, across signed and unsigned vectors from 8 to 64 bits. It checks both ordinary left shifts and saturation when maximum inputs are shifted.

## Important APIs/data structures
- `expected` contains ordinary shifted outputs and `expected_max` the all-saturated results for max-value inputs.
- `TEST_VQSHL_N*` expands to the immediate-count intrinsic overloads.
- `DECL_VARIABLE_ALL_VARIANTS` and `TEST_MACRO_ALL_VARIANTS_2_5(VLOAD, ...)` show that the test intentionally fans out across all widths and both 64-bit/128-bit vector sizes.

## Control flow
1. `exec_vqshl_n` declares all vector variants and loads baseline inputs from the shared `buffer`.
2. It applies arbitrary immediate shifts for each width/sign combination and checks the normal-path outputs against `expected`.
3. It replaces every vector with the maximum signed or unsigned lane value, reruns the same shifts, and checks the saturated results against `expected_max`.
4. `main` calls `exec_vqshl_n`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.

## Integration points
- Serves as the immediate-shift companion to the variable-shift file `vqshl.c`.
- Useful for validating GCC builtin lowering where the shift count is encoded in the intrinsic call rather than read from a vector register.

## Risks
- Shift counts are chosen manually and cover representative values rather than the complete legal range.
- The test does not explore negative shift counts because the `_n` family encodes positive immediate left shifts only.
- A change to shared buffer initialization would require the expected tables to be updated in lockstep.

## Test/build signals
- There are no `dg-*` controls in the file.
- Runtime checks must match exactly for all widths, signedness categories, and both vector sizes in both nominal and max-input phases.
