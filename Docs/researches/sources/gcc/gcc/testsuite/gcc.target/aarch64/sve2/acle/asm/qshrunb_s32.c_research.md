# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qshrunb_s32.c

## Purpose
- This file covers bottom-half narrowing shifts for signed 32-bit lanes.
- The cases are built around immediate narrowing boundaries so GCC must select the exact `*shrnb` opcode family, preserve signedness/rounding semantics, and keep source-vs-destination register choices intact.

## Important APIs/data structures
- The harness is expressed through TEST_TYPE_CHANGE_Z from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svuint16_t, svint32_t and the main ACLE entry points are svuint16_t, svint32_t, svqshrunb_n_s32, svqshrunb.
- Representative generated test functions are qshrunb_1_s32, qshrunb_2_s32, qshrunb_16_s32_tied1, qshrunb_16_s32_untied.
- The expected assembly patterns center on sqshrunb.

## Control flow
- Control flow is declarative rather than algorithmic: the file is a straight sequence of comment-delimited expectations followed by one macro invocation per test case.
- Most cases come in tied and untied destination forms so register allocation and alias handling are part of the contract, not incidental code shape.
- `check-function-bodies` is the terminal oracle, so success depends on the compiled function body matching the regex-like asm block immediately above each macro call.

## Dependencies
- The direct source dependency is "test_sve_acle.h", which supplies the `TEST_*` macros, operand naming conventions, and `CHECK_ASM` plumbing used by every case.
- DejaGNU directives in this file are { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.

## Integration points
- The file sits at the integration boundary between ACLE front-end intrinsic parsing, overload resolution between typed and overloaded forms, and AArch64 backend instruction selection.
- It also integrates with the testsuite's function-body matcher, which treats the adjacent asm comments as the expected contract for the compiler output.

## Risks
- The narrowing families are sensitive to off-by-one immediate acceptance, wrong bottom-vs-top half placement, and dropping the rounding or unsigned-saturating part of the contract.
- Across all families, the regex-style asm matcher can fail either because code generation regressed semantically or because innocuous register-allocation differences escaped the allowed alternatives in the comment blocks.

## Test/build signals
- Build/test mode is declared by { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The file defines 4 asm body checks, with representative cases qshrunb_1_s32, qshrunb_2_s32, qshrunb_16_s32_tied1, qshrunb_16_s32_untied.
- Passing output must contain the expected opcode family: sqshrunb.
