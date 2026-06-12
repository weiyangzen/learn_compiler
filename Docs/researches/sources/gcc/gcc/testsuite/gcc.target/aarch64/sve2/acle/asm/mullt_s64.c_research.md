# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mullt_s64.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmullt_s64`, `svmullt`, `svmullt_n_s64`. It verifies that the wrapper functions generated through `TEST_TYPE_CHANGE_Z`, `TEST_TYPE_CHANGE_ZX` lower to the expected assembly patterns, especially `smullt`, `mov`.

## Important APIs/Data Structures
- Harness macros used: `TEST_TYPE_CHANGE_Z`, `TEST_TYPE_CHANGE_ZX`.
- Intrinsics exercised: `svmullt_s64`, `svmullt`, `svmullt_n_s64`.
- Key vector/scalar types: `svint64_t`, `svint32_t`, `int32_t`.
- Expected instruction vocabulary in the comment regexes: `smullt`, `mov`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 7 named cases: `mullt_s64_tied1`, `mullt_s64_tied2`, `mullt_s64_untied`, `mullt_w0_s64_tied1`, `mullt_w0_s64_untied`, `mullt_11_s64_tied1`, `mullt_11_s64_untied`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; scalar register operand forms; immediate scalar operand forms.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmullt_s64`, `svmullt`, `svmullt_n_s64`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`smullt`, `mov`), so benign backend scheduling or register-allocation changes can break it.

## Test/Build Signals
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 7 wrapper case(s) and 3 intrinsic spelling(s) in this file.
