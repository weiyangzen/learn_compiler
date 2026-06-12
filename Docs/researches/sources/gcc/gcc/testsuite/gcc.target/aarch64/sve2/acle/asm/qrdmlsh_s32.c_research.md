# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrdmlsh_s32.c

## Purpose
- This file checks non-lane `svqrdmlsh*` lowering on signed 32-bit lanes.
- Coverage includes vector-vector forms plus scalar-register and constant multiplier forms so the backend must choose `sqrdmlsh` with the expected broadcast setup and alias-safe `movprfx` placement across 10 functions.

## Important APIs/data structures
- The harness is expressed through TEST_UNIFORM_Z, TEST_UNIFORM_ZX from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svint32_t and the main ACLE entry points are svint32_t, svqrdmlsh_s32, svqrdmlsh, svqrdmlsh_n_s32.
- Representative generated test functions are qrdmlsh_s32_tied1, qrdmlsh_s32_tied2, qrdmlsh_s32_tied3, qrdmlsh_s32_untied, qrdmlsh_w0_s32_tied1, qrdmlsh_w0_s32_tied2, and 4 more.
- The expected assembly patterns center on sqrdmlsh, mov, movprfx.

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
- Scalar-register and constant multiplier forms are vulnerable to extra broadcast moves, wrong alias handling, or accidental selection of a non-saturating multiply sequence.
- Across all families, the regex-style asm matcher can fail either because code generation regressed semantically or because innocuous register-allocation differences escaped the allowed alternatives in the comment blocks.

## Test/build signals
- Build/test mode is declared by { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The file defines 10 asm body checks, with representative cases qrdmlsh_s32_tied1, qrdmlsh_s32_tied2, qrdmlsh_s32_tied3, qrdmlsh_s32_untied, qrdmlsh_w0_s32_tied1, and 5 more.
- Passing output must contain the expected opcode family: sqrdmlsh, mov, movprfx.
