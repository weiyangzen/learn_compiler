# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vmaxnm_1.c

## Purpose
This file drives the floating-point vector test template for `vmaxnm`, including special handling expectations for NaNs, infinities, and signed zero in FP16 builds. It checks the numeric-maximum semantics rather than plain IEEE maximum propagation.

## Important APIs/Data Structures
Important interfaces are `INSN_NAME`, `TEST_MSG`, `HAS_FLOAT16_VARIANT`, the ordinary `expected` arrays, the special-case arrays such as `expected_nan` and `expected_inf`, and `binary_op_float.inc`. Those expectation tables are the central data structures consumed by the shared harness.

## Control Flow
The file encodes the reference answers and then hands execution to `binary_op_float.inc`. That template loads the standard floating-point buffers, calls `vmaxnm`/`vmaxnmq` variants, and runs ordinary plus special-value comparisons against the supplied reference vectors.

## Dependencies
Dependencies are `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`, and the floating-point binary-op template. FP16 coverage is gated by `__ARM_FEATURE_FP16_VECTOR_ARITHMETIC`, so the file intentionally changes breadth with target capabilities.

## Integration Points
This integrates directly with GCC’s floating-point AdvSIMD regression harness, exercising the ACLE builtin semantics that differ from plain `vmax` in the presence of NaNs.

## Risks
As with other template-driven files, failures may come from either the per-file expectations or the shared harness. The special-value tables also make the test sensitive to any semantic re-interpretation of NaN and zero handling.

## Test/Build Signals
File provides harness logic whose pass/fail behavior is determined by the surrounding DejaGnu runtime. Target/build directives present: { dg-require-effective-target arm_v8_2a_fp16_neon_hw. The execution harness is partially supplied by `binary_op_float.inc`.
