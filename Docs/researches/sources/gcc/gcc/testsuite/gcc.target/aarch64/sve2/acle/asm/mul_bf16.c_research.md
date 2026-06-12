# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mul_bf16.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmul_bf16_m`, `svmul_m`, `svmul_n_bf16_m`, `svmul_bf16_z`, `svmul_z`, `svmul_n_bf16_z`, and 4 more. It verifies that the wrapper functions generated through `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD` lower to the expected assembly patterns, especially `bfmul`, `mov`, `movprfx`, `fmov`, `(`, `|`, and 1 more.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`.
- Intrinsics exercised: `svmul_bf16_m`, `svmul_m`, `svmul_n_bf16_m`, `svmul_bf16_z`, `svmul_z`, `svmul_n_bf16_z`, `svmul_bf16_x`, `svmul_x`, `svmul_n_bf16_x`, `svptrue_b16`.
- Key vector/scalar types: `svbfloat16_t`, `__bf16`.
- Expected instruction vocabulary in the comment regexes: `bfmul`, `mov`, `movprfx`, `fmov`, `(`, `|`, `)`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 29 named cases: `mul_bf16_m_tied1`, `mul_bf16_m_tied2`, `mul_bf16_m_untied`, `mul_h4_bf16_m_tied1`, `mul_h4_bf16_m_untied`, `mul_1_bf16_m`, `mul_0p5_bf16_m`, `mul_m1_bf16_m`, `mul_m0p5_bf16_m`, `mul_m2_bf16_m_tied1`, `mul_m2_bf16_m_untied`, `mul_bf16_z_tied1`, `mul_bf16_z_tied2`, `mul_bf16_z_untied`, `mul_h4_bf16_z_tied1`, `mul_h4_bf16_z_untied`, and 13 more.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; scalar register operand forms.
- Target selection is refined in-source with `+sve-b16b16`, `+sme2`, so the wrappers are compiled only when the backend accepts the required extension set.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-do assemble { target aarch64_asm_sve-b16b16_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_sve-b16b16_ok } } } */`, `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Pragma-gated architectural features: `+sve-b16b16`, `+sme2`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmul_bf16_m`, `svmul_m`, `svmul_n_bf16_m`, `svmul_bf16_z`, `svmul_z`, `svmul_n_bf16_z`, `svmul_bf16_x`, `svmul_x`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`bfmul`, `mov`, `movprfx`, `fmov`, `(`, `|`, `)`), so benign backend scheduling or register-allocation changes can break it.
- Streaming-compatible target variants are conditionally enabled in-source, so behavior can diverge between ordinary SVE and streaming builds.

## Test/Build Signals
- Build-mode directives: `/* { dg-do assemble { target aarch64_asm_sve-b16b16_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_sve-b16b16_ok } } } */`.
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 29 wrapper case(s) and 10 intrinsic spelling(s) in this file.
