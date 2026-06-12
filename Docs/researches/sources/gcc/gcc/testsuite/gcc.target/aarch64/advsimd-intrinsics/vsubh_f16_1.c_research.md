# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vsubh_f16_1.c

## Purpose
This is a scalar FP16 subtraction test for `vsubh_f16`. It exists to verify the half-precision scalar intrinsic path separately from the vector templates and checks a curated set of finite and infinite results encoded as raw 16-bit values.

## Important APIs/Data Structures
Key pieces are `<arm_fp16.h>`, `INSN_NAME vsubh_f16`, the `expected` array of 16-bit payloads, and the type configuration macros (`INPUT_TYPE`, `OUTPUT_TYPE`, `OUTPUT_TYPE_SIZE`) consumed by `binary_scalar_op.inc`. Headers/templates referenced: `<arm_fp16.h>`; `"binary_scalar_op.inc"`. Key macros: `INFF`; `TEST_MSG`; `INSN_NAME`; `EXPECTED`; `INPUT_TYPE`; `OUTPUT_TYPE`; `OUTPUT_TYPE_SIZE`. Notable builtin/intrinsic calls: `__builtin_inf`.

## Control Flow
The source supplies the opcode selector, expected outputs, and type metadata, then includes `binary_scalar_op.inc` to generate the actual driver. The included template is expected to iterate over scalar test vectors, perform the intrinsic, and compare each result with `expected`.

## Dependencies
Dependencies are the FP16 target requirements in the DejaGnu directives, `<arm_fp16.h>`, and the local `binary_scalar_op.inc` template. The file is target-gated to hardware scalar FP16 support rather than software emulation. Local integration files named by this source: `binary_scalar_op.inc`.

## Integration Points
Integration is through the scalar-op template contract: this file is a parameterization layer for a reusable scalar intrinsic harness. It specifically exercises GCC's half-precision ACLE lowering and result encoding.

## Risks
Because the expectations are raw hexadecimal half values, the test is sensitive to any change in NaN/Inf handling or scalar FP16 lowering details. The template dependency also hides most control flow outside the visible source.

## Test/Build Signals
Target/options gates: `/* { dg-require-effective-target arm_v8_2a_fp16_scalar_hw } */`; `/* { dg-add-options arm_v8_2a_fp16_scalar } */`.
