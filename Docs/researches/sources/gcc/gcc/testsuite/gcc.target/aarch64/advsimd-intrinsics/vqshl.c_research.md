# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqshl.c

## Purpose
Provides wide coverage for `vqshl*` and `vqshlq*`, the saturating variable-shift intrinsics without rounding. It spans signed and unsigned integer vectors from 8 to 64 bits and stresses zero inputs, negative shift amounts, very large shift counts, maximum-value behavior, and 64-bit saturation corner cases.

## Important APIs/data structures
- The file defines many scenario-specific expected tables, including `expected_0`, `expected_0_neg`, `expected`, `expected_neg`, `expected_neg_large`, `expected_max_minus1`, `expected_max_large`, and `expected_64`.
- `TEST_VQSHL*` uses a signed `vector_shift` operand for all data types, reflecting the API contract for variable shifts.
- Bulk declaration helpers such as `DECL_VARIABLE_ALL_VARIANTS` and `DECL_VARIABLE_SIGNED_VARIANTS` expand coverage across widths and vector sizes.

## Control flow
1. `exec_vqshl` declares all integer vector variants plus signed shift vectors and clears shared results.
2. It first uses zero-valued data with width-boundary and over-width shift values to verify saturation handling on zero input, then checks `expected_0`.
3. It reruns with negative shift counts on zero input and checks `expected_0_neg`.
4. It reloads standard harness buffer data, applies mixed positive and negative shifts, and checks `expected` and `expected_neg`.
5. It then drives negative-input large-shift, max-input `-1`, max-input large-shift, and explicit 64-bit overflow scenarios, checking the corresponding expected tables.
6. `main` calls `exec_vqshl`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h` for shared buffer loading, lane mutation, result storage, and verification.

## Integration points
- This is a backend-facing stress test for GCC’s handling of variable shift counts, especially when the count width exceeds or equals the lane width.
- It complements `vqshl_n.c` by covering the operand-vector form rather than the immediate form.

## Risks
- The file is dense and manually curated; failures may require mapping a single expected table back to a very specific scenario.
- Endianness and store-order assumptions are baked into the expected hexadecimal arrays.
- Since the test covers many dimensions at once, a harness-level issue could create a large blast radius of failures.

## Test/build signals
- No local `dg-*` directives appear.
- Successful execution means every signed/unsigned width and both vector sizes match the expected results for all listed edge cases, including the dedicated 64-bit saturation checks.
