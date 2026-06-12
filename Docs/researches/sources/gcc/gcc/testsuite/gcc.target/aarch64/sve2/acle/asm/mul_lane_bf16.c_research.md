# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mul_lane_bf16.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmul_lane_bf16`, `svmul_lane`. It verifies that the wrapper functions generated through `TEST_UNIFORM_Z`, `TEST_DUAL_Z`, `TEST_DUAL_LANE_REG` lower to the expected assembly patterns, especially `bfmul`, `str`, `mov`, `ldr`.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_DUAL_Z`, `TEST_DUAL_LANE_REG`.
- Intrinsics exercised: `svmul_lane_bf16`, `svmul_lane`.
- Key vector/scalar types: `svbfloat16_t`.
- Expected instruction vocabulary in the comment regexes: `bfmul`, `str`, `mov`, `ldr`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 12 named cases: `mul_lane_0_bf16_tied1`, `mul_lane_0_bf16_tied2`, `mul_lane_0_bf16_untied`, `mul_lane_1_bf16`, `mul_lane_2_bf16`, `mul_lane_3_bf16`, `mul_lane_4_bf16`, `mul_lane_5_bf16`, `mul_lane_6_bf16`, `mul_lane_7_bf16`, `mul_lane_z7_bf16`, `mul_lane_z8_bf16`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; immediate scalar operand forms; high register lane sources that trigger save/restore or rematerialization.
- Target selection is refined in-source with `+sve-b16b16`, `+sme2`, so the wrappers are compiled only when the backend accepts the required extension set.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-do assemble { target aarch64_asm_sve-b16b16_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_sve-b16b16_ok } } } */`, `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Pragma-gated architectural features: `+sve-b16b16`, `+sme2`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmul_lane_bf16`, `svmul_lane`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`bfmul`, `str`, `mov`, `ldr`), so benign backend scheduling or register-allocation changes can break it.
- Streaming-compatible target variants are conditionally enabled in-source, so behavior can diverge between ordinary SVE and streaming builds.
- High-numbered architectural registers appear in the coverage, making the test sensitive to save/restore, rematerialization, and temporary register selection details.

## Test/Build Signals
- Build-mode directives: `/* { dg-do assemble { target aarch64_asm_sve-b16b16_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_sve-b16b16_ok } } } */`.
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 12 wrapper case(s) and 2 intrinsic spelling(s) in this file.
