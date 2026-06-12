# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vfmsh_f16_1.c

## Purpose
This file is a scalar FP16 fused multiply-subtract test for `vfmsh_f16`. It validates ternary semantics against a fixed table of half-precision result encodings, including zero and infinity cases.

## Important APIs/Data Structures
The important contract is `EXPECTED`, `INPUT_TYPE`, `OUTPUT_TYPE`, `OUTPUT_TYPE_SIZE`, and the template `ternary_scalar_op.inc`. The `expected[]` array is the key data structure because it records the exact 16-bit results the scalar helper must produce.

## Control Flow
The file contributes operand and expectation data, while `ternary_scalar_op.inc` supplies the execution loop. The template invokes `vfmsh_f16` for each test tuple and compares the raw 16-bit result against `expected[]`.

## Dependencies
Dependencies are `arm_fp16.h` plus the FP16 scalar target requirements encoded in the file directives. No vector support headers or reference buffers are needed here.

## Integration Points
This test integrates with the same scalar-template infrastructure used by other ACLE scalar cases, but it exercises a ternary intrinsic path rather than a unary/binary one.

## Risks
Coverage is only as broad as the baked input set. Since the driver is template-based and the file stores raw half encodings, debugging a mismatch requires separating intrinsic semantics from template plumbing.

## Test/Build Signals
File provides harness logic whose pass/fail behavior is determined by the surrounding DejaGnu runtime. Target/build directives present: { dg-require-effective-target arm_v8_2a_fp16_scalar_hw; { dg-add-options arm_v8_2a_fp16_scalar. The execution harness is partially supplied by `ternary_scalar_op.inc`.
