# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vrecpeh_f16_1.c

## Purpose
Validates the scalar FP16 reciprocal-estimate intrinsic `vrecpeh_f16` using a small table of hand-picked half-precision inputs and exact expected half-precision bit patterns.

## Important APIs/data structures
- Macros `A` through `H` define eight scalar FP16 input constants.
- `RECP_A` through `RECP_H` encode the expected reciprocal-estimate bit patterns for those inputs.
- `input[]` and `expected[]` are fed to the shared `unary_scalar_op.inc` template through `INPUT`, `EXPECTED`, `INPUT_TYPE`, and `OUTPUT_TYPE` configuration macros.

## Control flow
1. The file defines the scalar inputs and expected bit patterns.
2. It configures `TEST_MSG`, `INSN_NAME`, and type macros for the shared unary scalar test template.
3. `unary_scalar_op.inc` supplies the executable loop, intrinsic invocation, and result checking.

## Dependencies
- `<arm_fp16.h>` for scalar FP16 support.
- `unary_scalar_op.inc` for the actual per-element execution logic.
- `dg-require-effective-target arm_v8_2a_fp16_scalar_hw` and `dg-add-options arm_v8_2a_fp16_scalar` enforce the required scalar FP16 target capability.

## Integration points
- This is a scalar-only complement to the vector reciprocal-estimate tests.
- It integrates through the testsuite’s scalar unary-operation template rather than the Neon vector harness.

## Risks
- The test is exact-bit-pattern based, so any architectural or builtin interpretation mismatch will fail immediately.
- Template-driven execution means the control path is indirect from this file alone.
- Coverage is limited to eight fixed inputs and does not include NaN or infinity cases.

## Test/build signals
- The `dg-require-effective-target`, `dg-add-options`, and `dg-skip-if` directives are the primary build-time gating signals.
- Runtime success is defined by the template matching each scalar result against the corresponding `expected[]` half-precision bit pattern.
