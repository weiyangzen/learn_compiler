# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqsub.c

## Purpose
Covers saturating subtraction through `vqsub*` and `vqsubq*`, including several corner cases that need more than the default shared template coverage. This file is notable because it plugs extra scenarios into a common include-driven binary saturating operation harness.

## Important APIs/data structures
- `INSN_NAME`, `TEST_MSG`, and `EXTRA_TESTS` configure the included `binary_sat_op.inc` template to instantiate `vqsub`.
- Baseline expected tables cover signed and unsigned subtraction across 8/16/32/64-bit lanes and both vector sizes.
- Additional expected tables such as `expected_64`, `expected_64_2`, `expected_64_3`, `expected_lt_64_1`, and `expected_lt_64_2` support custom edge-case checks inside `vqsub_extras`.

## Control flow
1. The included `binary_sat_op.inc` supplies the standard `vqsub` test flow using the configured macros and top-level expected tables.
2. `vqsub_extras` adds targeted scenarios: subtracting zero on 64-bit lanes, subtracting non-zero 64-bit values, forcing cumulative saturation on 64-bit signed and unsigned vectors, and smaller-width signed/unsigned corner cases.
3. Each extra block reinitializes inputs with `VDUP` or `VLOAD`, invokes `TEST_BINARY_SAT_OP`, and validates against the corresponding expected table.
4. The include-driven main flow and the explicit extra hook together define the full file behavior.

## Dependencies
- `binary_sat_op.inc` is the key dependency and is intentionally parameterized by the macros defined at the top of this file.
- `arm-neon-ref.h` and `compute-ref-data.h` are pulled indirectly by the include template and directly used through macros such as `CHECK`, `VDUP`, and `VLOAD`.

## Integration points
- This file integrates with the testsuite’s reusable saturating-binary-op framework rather than spelling out a standalone `exec_*` function.
- The `EXTRA_TESTS` hook is the main extension point; without it, subtle 64-bit saturation paths would be under-tested.

## Risks
- Because much of the execution flow lives in `binary_sat_op.inc`, understanding failures requires reading both this file and the included template.
- The file relies heavily on manually selected edge constants around signed minima/maxima and unsigned underflow.
- Include-driven structure can hide control flow from quick readers, making maintenance harder than in the fully explicit test sources nearby.

## Test/build signals
- No file-local `dg-*` directives appear.
- Correct behavior is signaled by both the template’s standard `vqsub` checks and the extra 64-bit/smaller-width saturation checks in `vqsub_extras`.
