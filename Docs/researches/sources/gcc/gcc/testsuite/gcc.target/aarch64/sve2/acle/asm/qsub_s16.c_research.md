# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qsub_s16.c

## Purpose
- This file validates saturating subtract lowering on signed 16-bit lanes.
- The coverage spans vector-vector, scalar-register, and constant subtracts, plus `_m`, `_z`, and `_x` predicate policy variants and negative-immediate cases that should canonicalize from subtract into `sqadd`.

## Important APIs/data structures
- The harness is expressed through TEST_UNIFORM_Z, TEST_UNIFORM_ZX from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svint16_t and the main ACLE entry points are svint16_t, svqsub_s16, svqsub, svqsub_n_s16, svqsub_s16_m, svqsub_m, svqsub_n_s16_m, svqsub_s16_z, svqsub_z, svqsub_n_s16_z, and 3 more.
- Representative generated test functions are qsub_s16_tied1, qsub_s16_tied2, qsub_s16_untied, qsub_w0_s16_tied1, qsub_w0_s16_untied, qsub_1_s16_tied1, and 46 more.
- The expected assembly patterns center on sqsub, mov, movprfx, sqadd, sqsubr.

## Control flow
- Control flow is declarative rather than algorithmic: the file is a straight sequence of comment-delimited expectations followed by one macro invocation per test case.
- Most cases come in tied and untied destination forms so register allocation and alias handling are part of the contract, not incidental code shape.
- Predicate-policy suffixes (`_m`, `_z`, `_x`) split control-flow expectations between merge, zeroing, and don't-care result handling, which shows up in `movprfx` and masked instruction forms rather than in C branches.
- `check-function-bodies` is the terminal oracle, so success depends on the compiled function body matching the regex-like asm block immediately above each macro call.

## Dependencies
- The direct source dependency is "test_sve_acle.h", which supplies the `TEST_*` macros, operand naming conventions, and `CHECK_ASM` plumbing used by every case.
- DejaGNU directives in this file are { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.

## Integration points
- The file sits at the integration boundary between ACLE front-end intrinsic parsing, overload resolution between typed and overloaded forms, and AArch64 backend instruction selection.
- It also integrates with the testsuite's function-body matcher, which treats the adjacent asm comments as the expected contract for the compiler output.
- The policy-suffixed variants integrate predicate lowering with `movprfx` generation, masked forms, and canonicalization of immediate shift/subtract forms into equivalent right-shift or add opcodes when required.

## Risks
- Immediate canonicalization is the main trap here: negative constants should become `sqadd`, and masked forms must preserve predicate semantics without losing saturation.
- Across all families, the regex-style asm matcher can fail either because code generation regressed semantically or because innocuous register-allocation differences escaped the allowed alternatives in the comment blocks.

## Test/build signals
- Build/test mode is declared by { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The file defines 52 asm body checks, with representative cases qsub_s16_tied1, qsub_s16_tied2, qsub_s16_untied, qsub_w0_s16_tied1, qsub_w0_s16_untied, and 47 more.
- Passing output must contain the expected opcode family: sqsub, mov, movprfx, sqadd, sqsubr.
