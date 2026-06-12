# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qshlu_s16.c

## Purpose
- This file checks saturating shift-left lowering for signed vectors on signed 16-bit lanes.
- Coverage includes predicate policy variants, vector and scalar shift counts, and immediate edge values where negative counts must canonicalize to right shifts while positive counts stay on `sqshl` or `uqshl` forms.

## Important APIs/data structures
- The harness is expressed through TEST_DUAL_Z_REV from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svuint16_t, svint16_t and the main ACLE entry points are svuint16_t, svint16_t, svqshlu_n_s16_m, svqshlu_m, svqshlu_n_s16_z, svqshlu_z, svqshlu_n_s16_x, svqshlu_x.
- Representative generated test functions are qshlu_0_s16_m_tied1, qshlu_0_s16_m_untied, qshlu_1_s16_m_tied1, qshlu_1_s16_m_untied, qshlu_15_s16_m_tied1, qshlu_15_s16_m_untied, and 12 more.
- The expected assembly patterns center on sqshlu, movprfx.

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
- Negative immediate counts are a common hazard because they should map to right-shift opcodes (`asr`, `lsr`, or `urshr`) instead of the left-shift opcode family, and the reverse-operand forms can legitimately choose `*shlr` variants.
- Across all families, the regex-style asm matcher can fail either because code generation regressed semantically or because innocuous register-allocation differences escaped the allowed alternatives in the comment blocks.

## Test/build signals
- Build/test mode is declared by { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The file defines 18 asm body checks, with representative cases qshlu_0_s16_m_tied1, qshlu_0_s16_m_untied, qshlu_1_s16_m_tied1, qshlu_1_s16_m_untied, qshlu_15_s16_m_tied1, and 13 more.
- Passing output must contain the expected opcode family: sqshlu, movprfx.
