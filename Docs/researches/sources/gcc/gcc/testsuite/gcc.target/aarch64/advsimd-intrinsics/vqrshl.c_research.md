# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrshl.c

## Purpose
Exercises `vqrshl*` and `vqrshlq*`, the saturating rounding variable-shift intrinsics, across signed and unsigned integer vectors from 8-bit through 64-bit lanes. The file is a broad edge-case test for zero input, negative shift counts, large positive shifts, and saturating limit behavior.

## Important APIs/data structures
- Multiple expected tables encode scenario-specific results: `expected_0`, `expected_0_neg`, `expected`, `expected_neg`, `expected_minus1`, `expected_minus3`, `expected_large_sh`, and `expected_neg_large_sh`.
- `TEST_VQRSHL*` macros dispatch to the signed shift-count intrinsics, using a separate signed `vector_shift` operand even when the shifted data is unsigned.
- `DECL_VARIABLE_ALL_VARIANTS` and `DECL_VARIABLE_SIGNED_VARIANTS` show that the file intentionally covers both 64-bit and 128-bit vectors and all integer widths.

## Control flow
1. `exec_vqrshl` declares every integer vector variant plus signed shift vectors.
2. It first fills all data vectors with zero and shift vectors with near-width or over-width values to verify saturation boundaries on zero input, then checks `expected_0`.
3. It reruns with negative shift counts to validate right-shift rounding on zero input and checks `expected_0_neg`.
4. It reloads ordinary buffer data, applies mixed positive and negative shifts, and checks both `expected` and `expected_neg`.
5. It then constructs max-input and large-shift scenarios, including `-1`, `-3`, width-sized shifts, and negative large shifts, checking the remaining scenario tables.
6. `main` invokes `exec_vqrshl`.

## Dependencies
- `<arm_neon.h>` for the intrinsic family.
- `arm-neon-ref.h` and `compute-ref-data.h` for the bulk declaration macros, shared buffers, result arrays, and comparison helpers.

## Integration points
- This is one of the heavier harness users in the directory, relying on shared macros to fan out identical logic over many type/width combinations.
- It validates GCC’s lowering of signed shift-count operands, which is a distinct integration point from immediate-shift files such as `vqshl_n.c`.

## Risks
- The file is brittle by design: many hard-coded expected tables depend on exact lane ordering, rounding rules, and saturation semantics.
- Because it compresses many scenarios into one source, a failure can require careful diagnosis to map a check back to the triggering shift pattern.
- Coverage is wide but not exhaustive for all possible shift counts; it chooses sentinel values around architectural boundaries.

## Test/build signals
- No local `dg-*` directives appear.
- Build success alone is not enough; runtime `CHECK` output must match every scenario table across all widths and both signedness families.
