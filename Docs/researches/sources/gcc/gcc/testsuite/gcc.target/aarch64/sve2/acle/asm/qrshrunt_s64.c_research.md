# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrshrunt_s64.c

## Purpose
- This file exercises SVE2.1 x2 narrowing for signed 64-bit lanes.
- It checks that two-register inputs are narrowed with one `sqrshrn`, `uqrshrn`, or `sqrshrun` instruction and that the file is gated correctly between assemble-only and compile-only modes depending on `aarch64_asm_sve2p1_ok`.

## Important APIs/data structures
- The harness is expressed through TEST_DUAL_Z from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svuint32_t, svint64_t and the main ACLE entry points are svuint32_t, svint64_t, svqrshrunt_n_s64, svqrshrunt.
- Representative generated test functions are qrshrunt_1_s64, qrshrunt_2_s64, qrshrunt_32_s64_tied1, qrshrunt_32_s64_untied.
- The expected assembly patterns center on sqrshrunt, mov.

## Control flow
- Control flow is declarative rather than algorithmic: the file is a straight sequence of comment-delimited expectations followed by one macro invocation per test case.
- Most cases come in tied and untied destination forms so register allocation and alias handling are part of the contract, not incidental code shape.
- The x2 narrow files have no runtime path split either; the notable control split is in the DejaGNU directives, which assemble only when SVE2.1 asm is accepted and otherwise fall back to compile-only coverage.
- `check-function-bodies` is the terminal oracle, so success depends on the compiled function body matching the regex-like asm block immediately above each macro call.

## Dependencies
- The direct source dependency is "test_sve_acle.h", which supplies the `TEST_*` macros, operand naming conventions, and `CHECK_ASM` plumbing used by every case.
- DejaGNU directives in this file are { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.

## Integration points
- The file sits at the integration boundary between ACLE front-end intrinsic parsing, overload resolution between typed and overloaded forms, and AArch64 backend instruction selection.
- It also integrates with the testsuite's function-body matcher, which treats the adjacent asm comments as the expected contract for the compiler output.
- The x2 cases additionally integrate target-feature gating, since the source wants SVE2.1 syntax and optionally SME2 when `STREAMING_COMPATIBLE` is defined.

## Risks
- The narrowing families are sensitive to off-by-one immediate acceptance, wrong bottom-vs-top half placement, and dropping the rounding or unsigned-saturating part of the contract.
- Across all families, the regex-style asm matcher can fail either because code generation regressed semantically or because innocuous register-allocation differences escaped the allowed alternatives in the comment blocks.

## Test/build signals
- Build/test mode is declared by { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The file defines 4 asm body checks, with representative cases qrshrunt_1_s64, qrshrunt_2_s64, qrshrunt_32_s64_tied1, qrshrunt_32_s64_untied.
- Passing output must contain the expected opcode family: sqrshrunt, mov.
