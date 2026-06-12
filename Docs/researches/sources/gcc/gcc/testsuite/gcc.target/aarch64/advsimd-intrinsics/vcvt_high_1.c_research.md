# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vcvt_high_1.c

## Purpose
This runtime test exercises `vcvt_high_f32_f64` and `vcvt_high_f64_f32` with hard-coded bit patterns and tolerance-based comparisons. It exists to validate semantic behavior directly instead of relying on the generic reference harness.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vcreate_f32`, `vcombine_f64`, `vcreate_f64`, `vcvt_high_f32_f64`, `vgetq_lane_f32`, `vcombine_f32`, `vcvt_high_f64_f32`, `vgetq_lane_f64`.
- Locally declared functions include `foo`, `bar`, `main`.

## Control Flow
- `main` calls `foo` and `bar`.
- `foo` constructs inputs from literal bit patterns, runs `vcvt_high_f32_f64`, extracts each resulting lane with `vgetq_lane_f32`, and checks the value against a tolerance window before calling `abort` on failure.
- `bar` repeats the same strategy for `vcvt_high_f64_f32` using double-precision lanes.

## Dependencies
- Direct includes: `arm_neon.h`.
- DejaGNU gating and options are embedded inline, for example `{ dg-skip-if "" { arm*-*-* } }`.

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- Files with a visible `main` also integrate with the testsuite runtime driver, which treats a normal return as pass and `abort` or mismatched checks as failure.

## Risks
- Coverage is target-dependent; unsupported FP16, BF16, dot-product, complex, or endianness configurations will skip the test entirely rather than exercising the code path.

## Test/Build Signals
- Runtime failure signal: explicit `abort` calls mark any mismatched lane value or accumulator result immediately.
