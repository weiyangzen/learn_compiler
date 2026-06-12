# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vmaxh_f16_1.c

## Purpose
This file is a scalar FP16 correctness test for `vmaxh_f16`. It supplies fixed half-precision inputs and expected 16-bit encodings so the included template can verify exact ACLE scalar behavior, including special-value handling where present.

## Important APIs/Data Structures
Important interfaces are `INPUT_1`/`INPUT_2`, `EXPECTED`, `INPUT_TYPE`, `OUTPUT_TYPE`, `OUTPUT_TYPE_SIZE`, and the template `binary_scalar_op.inc`. The explicit `expected[]` table is the canonical data structure, expressed in raw half-precision bit patterns instead of decimal comparisons.

## Control Flow
The file itself only defines the data contract and names the intrinsic through `INSN_NAME`; the actual loop, call sequence, and comparisons are delegated to `binary_scalar_op.inc`. That template reads the provided arrays, invokes the scalar intrinsic for each case, and checks the resulting 16-bit representation against the expected table.

## Dependencies
Dependencies are `arm_fp16.h` and the FP16 feature directives { dg-require-effective-target arm_v8_2a_fp16_scalar_hw; { dg-add-options arm_v8_2a_fp16_scalar; { dg-skip-if "" { arm*-*-* }. No vector helper headers are involved because these are scalar-only ACLE entry points.

## Integration Points
The integration point is the shared scalar template used by the testsuite. This lets the file focus on operand selection and expected bit patterns while reusing one standardized driver for execution and mismatch reporting.

## Risks
Because the control flow lives in the included template, local readers must understand that helper to debug harness issues. The test also hard-codes exact half encodings, so any change in reference expectations requires careful bit-level review.

## Test/Build Signals
File provides harness logic whose pass/fail behavior is determined by the surrounding DejaGnu runtime. Target/build directives present: { dg-require-effective-target arm_v8_2a_fp16_scalar_hw; { dg-add-options arm_v8_2a_fp16_scalar; { dg-skip-if "" { arm*-*-* }. The execution harness is partially supplied by `binary_scalar_op.inc`.
