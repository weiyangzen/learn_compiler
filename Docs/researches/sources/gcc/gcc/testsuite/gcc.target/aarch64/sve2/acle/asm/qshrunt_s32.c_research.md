# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qshrunt_s32.c

## Purpose
- This file covers top-half narrowing merge operations for signed 32-bit lanes.
- It checks that the destination low half is preserved while the shifted narrow result is inserted into the top half using the expected `*shrnt` or `*shrunt` opcode, including untied destination patterns.

## Important APIs/data structures
- The harness is expressed through TEST_DUAL_Z from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svuint16_t, svint32_t and the main ACLE entry points are svuint16_t, svint32_t, svqshrunt_n_s32, svqshrunt.
- Representative generated test functions are qshrunt_1_s32, qshrunt_2_s32, qshrunt_16_s32_tied1, qshrunt_16_s32_untied.
- The expected assembly patterns center on sqshrunt, mov.

## Control flow
- Control flow is declarative rather than algorithmic: the file is a straight sequence of comment-delimited expectations followed by one macro invocation per test case.
- Most cases come in tied and untied destination forms so register allocation and alias handling are part of the contract, not incidental code shape.
- The top-half narrowing files also encode destination-preservation behavior: the first vector argument survives in the low half while the shifted narrow result is inserted into the upper half.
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
- The file defines 4 asm body checks, with representative cases qshrunt_1_s32, qshrunt_2_s32, qshrunt_16_s32_tied1, qshrunt_16_s32_untied.
- Passing output must contain the expected opcode family: sqshrunt, mov.
