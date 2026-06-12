# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vceq.c

## Purpose
This file drives a vector comparison test for `vceq`. It provides expected masks and, where needed, extra coverage such as polynomial or floating-point variants before delegating to `cmp_op.inc`.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vceq`.
- Expected-value fixtures are carried in symbols such as `expected`, `expected_uint`, `expected_q_uint`, `expected_float`, `expected_q_float`, `expected_uint2`, `expected_uint3`, `expected_uint4`, typically encoded as lane-wise hexadecimal results.
- Configuration macros `INSN_NAME`, `TEST_MSG`, `EXTRA_TESTS` parameterize the shared test logic or identify the tested intrinsic family.
- The local translation unit is structurally dependent on the included template `cmp_op.inc`, which consumes the macros and tables defined here.

## Control Flow
- The local file acts as a parameter block for a shared vector test template rather than spelling out the full execution routine itself.
- Visible control decisions are limited to macro definitions, expected-value tables, optional extra-test hooks, and feature guards that enable or disable specific data types.

## Dependencies
- Direct includes: `cmp_op.inc`.

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- Its primary integration point is the included template layer, which turns local macro definitions into a complete compile-time or runtime test case.

## Risks
- Hex-encoded floating-point expectations are sensitive to architecture support, rounding mode assumptions, and exact intrinsic semantics for NaN, signed zero, and saturation-like edge cases.
- Because most execution logic lives in an included template, a local report can only infer template behavior from the wrapper contract exposed in this file.

## Test/Build Signals
- Primary signal: locally declared expected tables and test macros indicate this file participates in the standard AdvSIMD self-check flow even when the shared template body is not shown here.
