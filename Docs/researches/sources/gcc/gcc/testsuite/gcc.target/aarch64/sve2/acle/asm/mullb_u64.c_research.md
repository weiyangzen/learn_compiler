# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mullb_u64.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmullb_u64`, `svmullb`, `svmullb_n_u64`. It verifies that the wrapper functions generated through `TEST_TYPE_CHANGE_Z`, `TEST_TYPE_CHANGE_ZX` lower to the expected assembly patterns, especially `umullb`, `mov`.

## Important APIs/Data Structures
- Harness macros used: `TEST_TYPE_CHANGE_Z`, `TEST_TYPE_CHANGE_ZX`.
- Intrinsics exercised: `svmullb_u64`, `svmullb`, `svmullb_n_u64`.
- Key vector/scalar types: `svuint64_t`, `svuint32_t`, `uint32_t`.
- Expected instruction vocabulary in the comment regexes: `umullb`, `mov`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 7 named cases: `mullb_u64_tied1`, `mullb_u64_tied2`, `mullb_u64_untied`, `mullb_w0_u64_tied1`, `mullb_w0_u64_untied`, `mullb_11_u64_tied1`, `mullb_11_u64_untied`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; scalar register operand forms; immediate scalar operand forms.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmullb_u64`, `svmullb`, `svmullb_n_u64`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`umullb`, `mov`), so benign backend scheduling or register-allocation changes can break it.

## Test/Build Signals
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 7 wrapper case(s) and 3 intrinsic spelling(s) in this file.
