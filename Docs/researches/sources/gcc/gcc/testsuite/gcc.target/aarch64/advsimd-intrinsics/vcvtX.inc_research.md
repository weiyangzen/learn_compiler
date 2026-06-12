# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vcvtX.inc

## Purpose
This file is the reusable template behind multiple FP16 vector conversion-with-rounding tests. It materializes a complete test program from macros supplied by wrapper files such as `vcvta_1.c`, `vcvtm_1.c`, and `vcvtp_1.c`.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vcvt`.
- Expected-value fixtures are carried in symbols such as `expected`, `expected_rounding`, typically encoded as lane-wise hexadecimal results.
- Locally declared functions include `main`.
- Local input fixtures referenced in this file include `input`.

## Control Flow
- `main` expands to a concrete `exec_<INSN_NAME>` entry point and runs it once.
- The template loads default vector data, perturbs selected FP16 lanes to introduce fractional values, then runs scalar and quad conversions through `TEST_VCVT` macro expansions.
- It reruns the same opcode family with specially prepared rounding inputs and finally invokes `EXTRA_TESTS` when the wrapper provides additional coverage.

## Dependencies

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- Files with a visible `main` also integrate with the testsuite runtime driver, which treats a normal return as pass and `abort` or mismatched checks as failure.

## Risks
- Hex-encoded floating-point expectations are sensitive to architecture support, rounding mode assumptions, and exact intrinsic semantics for NaN, signed zero, and saturation-like edge cases.

## Test/Build Signals
- Primary signal: locally declared expected tables and test macros indicate this file participates in the standard AdvSIMD self-check flow even when the shared template body is not shown here.
