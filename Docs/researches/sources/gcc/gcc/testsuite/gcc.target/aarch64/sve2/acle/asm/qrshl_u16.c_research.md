# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrshl_u16.c

## Purpose
- This file tests saturating rounded shift-left ACLE lowering for unsigned data on unsigned 16-bit lanes.
- It spans merge (`_m`), zeroing (`_z`), and don't-care (`_x`) predicate policies, plus vector shift counts, scalar shift counts, and signed immediate edge cases that can lower to right-shift instructions for negative amounts.

## Important APIs/data structures
- The harness is expressed through TEST_DUAL_Z, TEST_DUAL_Z_REV, TEST_UNIFORM_ZX, TEST_UNIFORM_Z from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svuint16_t, svint16_t and the main ACLE entry points are svuint16_t, svint16_t, svqrshl_u16_m, svqrshl_m, svqrshl_n_u16_m, svqrshl_u16_z, svqrshl_z, svqrshl_n_u16_z, svqrshl_u16_x, svqrshl_x, and 1 more.
- Representative generated test functions are qrshl_u16_m_tied1, qrshl_u16_m_tied2, qrshl_u16_m_untied, qrshl_w0_u16_m_tied1, qrshl_m16_u16_m, qrshl_m2_u16_m, and 32 more.
- The expected assembly patterns center on uqrshl, mov, movprfx, qrshl_w0_u16_m_untied, urshr, uqshl, uqrshlr.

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
- The file defines 38 asm body checks, with representative cases qrshl_u16_m_tied1, qrshl_u16_m_tied2, qrshl_u16_m_untied, qrshl_w0_u16_m_tied1, qrshl_m16_u16_m, and 33 more.
- Passing output must contain the expected opcode family: uqrshl, mov, movprfx, qrshl_w0_u16_m_untied, urshr, uqshl, uqrshlr.
- At least one pattern is intentionally marked `xfail`, so a clean body match is not required for that specific case until the known backend limitation is resolved.
