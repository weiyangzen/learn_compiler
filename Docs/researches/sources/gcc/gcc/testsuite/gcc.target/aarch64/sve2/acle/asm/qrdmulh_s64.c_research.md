# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrdmulh_s64.c

## Purpose
- This file checks non-lane `svqrdmulh*` lowering on signed 64-bit lanes.
- The cases combine pure vector forms with scalar-register and immediate-style multipliers so code generation must keep the expected `sqrdmulh` form without introducing extra data movement.

## Important APIs/data structures
- The harness is expressed through TEST_UNIFORM_Z, TEST_UNIFORM_ZX from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svint64_t and the main ACLE entry points are svint64_t, svqrdmulh_s64, svqrdmulh, svqrdmulh_n_s64.
- Representative generated test functions are qrdmulh_s64_tied1, qrdmulh_s64_tied2, qrdmulh_s64_untied, qrdmulh_x0_s64_tied1, qrdmulh_x0_s64_untied, qrdmulh_11_s64_tied1, and 1 more.
- The expected assembly patterns center on sqrdmulh, mov.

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
- The file defines 7 asm body checks, with representative cases qrdmulh_s64_tied1, qrdmulh_s64_tied2, qrdmulh_s64_untied, qrdmulh_x0_s64_tied1, qrdmulh_x0_s64_untied, and 2 more.
- Passing output must contain the expected opcode family: sqrdmulh, mov.
