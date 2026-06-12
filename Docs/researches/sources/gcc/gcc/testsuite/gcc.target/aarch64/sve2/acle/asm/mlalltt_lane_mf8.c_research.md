# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mlalltt_lane_mf8.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmlalltt_lane_f32_mf8_fpm`, `svmlalltt_lane_fpm`. It verifies that the wrapper functions generated through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_LANE_REG` lower to the expected assembly patterns, especially `msr`, `fmlalltt`, `mov`, `movprfx`, `ldr`.

## Important APIs/Data Structures
- Harness macros used: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_LANE_REG`.
- Intrinsics exercised: `svmlalltt_lane_f32_mf8_fpm`, `svmlalltt_lane_fpm`.
- Key vector/scalar types: `svfloat32_t`, `svmfloat8_t`.
- Expected instruction vocabulary in the comment regexes: `msr`, `fmlalltt`, `mov`, `movprfx`, `ldr`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 7 named cases: `mlalltt_lane_0_f16_tied1`, `mlalltt_lane_0_f32_tied2`, `mlalltt_lane_0_f32_tied3`, `mlalltt_lane_0_f32_untied`, `mlalltt_lane_1_f32`, `mlalltt_lane_z8_f32`, `mlalltt_lane_z16_f32`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; high register lane sources that trigger save/restore or rematerialization.
- Target selection is refined in-source with `+fp8fma`, `+ssve-fp8fma`, so the wrappers are compiled only when the backend accepts the required extension set.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-do assemble { target aarch64_asm_fp8fma_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_fp8fma_ok } } } */`, `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Pragma-gated architectural features: `+fp8fma`, `+ssve-fp8fma`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmlalltt_lane_f32_mf8_fpm`, `svmlalltt_lane_fpm`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`msr`, `fmlalltt`, `mov`, `movprfx`, `ldr`), so benign backend scheduling or register-allocation changes can break it.
- Streaming-compatible target variants are conditionally enabled in-source, so behavior can diverge between ordinary SVE and streaming builds.
- High-numbered architectural registers appear in the coverage, making the test sensitive to save/restore, rematerialization, and temporary register selection details.

## Test/Build Signals
- Build-mode directives: `/* { dg-do assemble { target aarch64_asm_fp8fma_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_fp8fma_ok } } } */`.
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 7 wrapper case(s) and 2 intrinsic spelling(s) in this file.
