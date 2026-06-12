# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qshl_u16.c

## Purpose
- This file checks saturating shift-left lowering for unsigned vectors on unsigned 16-bit lanes.
- Coverage includes predicate policy variants, vector and scalar shift counts, and immediate edge values where negative counts must canonicalize to right shifts while positive counts stay on `sqshl` or `uqshl` forms.

## Important APIs/data structures
- The harness is expressed through TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_UNIFORM_ZX, TEST_UNIFORM_Z from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svuint16_t, svint16_t and the main ACLE entry points are svuint16_t, svint16_t, svqshl_u16_m, svqshl_m, svqshl_n_u16_m, svqshl_u16_z, svqshl_z, svqshl_n_u16_z, svqshl_u16_x, svqshl_x, and 1 more.
- Representative generated test functions are qshl_u16_m_tied1, qshl_u16_m_tied2, qshl_u16_m_untied, qshl_w0_u16_m_tied1, qshl_m16_u16_m, qshl_m2_u16_m, and 32 more.
- The expected assembly patterns center on uqshl, mov, movprfx, qshl_w0_u16_m_untied, lsr, uqshlr.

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
- This file also carries an `xfail` expectation on at least one pattern, which marks a known backend mismatch and should be watched if surrounding code generation changes.
- Across all families, the regex-style asm matcher can fail either because code generation regressed semantically or because innocuous register-allocation differences escaped the allowed alternatives in the comment blocks.

## Test/build signals
- Build/test mode is declared by { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The file defines 38 asm body checks, with representative cases qshl_u16_m_tied1, qshl_u16_m_tied2, qshl_u16_m_untied, qshl_w0_u16_m_tied1, qshl_m16_u16_m, and 33 more.
- Passing output must contain the expected opcode family: uqshl, mov, movprfx, qshl_w0_u16_m_untied, lsr, uqshlr.
- At least one pattern is intentionally marked `xfail`, so a clean body match is not required for that specific case until the known backend limitation is resolved.
