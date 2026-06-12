# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vadd.c

## Purpose
This source configures a generic vector test for `vadd`. The local file contributes opcode naming and expected tables, while `binary_op.inc` supplies the reusable test body.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vadd`.
- Expected-value fixtures are carried in symbols such as `expected`, `expected_float32`, `expected_float16`, typically encoded as lane-wise hexadecimal results.
- Configuration macros `INSN_NAME`, `TEST_MSG`, `EXTRA_TESTS` parameterize the shared test logic or identify the tested intrinsic family.
- The local translation unit is structurally dependent on the included template `binary_op.inc`, which consumes the macros and tables defined here.

## Control Flow
- The local file acts as a parameter block for a shared vector test template rather than spelling out the full execution routine itself.
- Visible control decisions are limited to macro definitions, expected-value tables, optional extra-test hooks, and feature guards that enable or disable specific data types.

## Dependencies
- Direct includes: `binary_op.inc`.

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- Its primary integration point is the included template layer, which turns local macro definitions into a complete compile-time or runtime test case.

## Risks
- Because most execution logic lives in an included template, a local report can only infer template behavior from the wrapper contract exposed in this file.

## Test/Build Signals
- Primary signal: locally declared expected tables and test macros indicate this file participates in the standard AdvSIMD self-check flow even when the shared template body is not shown here.
