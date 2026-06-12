# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrshrun_u16_x2.c

## Purpose
- This file exercises SVE2.1 x2 narrowing for unsigned 16-bit lanes.
- It checks that two-register inputs are narrowed with one `sqrshrn`, `uqrshrn`, or `sqrshrun` instruction and that the file is gated correctly between assemble-only and compile-only modes depending on `aarch64_asm_sve2p1_ok`.

## Important APIs/data structures
- The harness is expressed through TEST_X2_NARROW from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svint32x2_t, svuint16_t and the main ACLE entry points are sve2p1, svint32x2_t, svuint16_t, svqrshrun_n_u16_s32_x2, svqrshrun_u16.
- Representative generated test functions are qrshrun_z0_z0_1, qrshrun_z0_z6_16, qrshrun_z0_z29_13, qrshrun_z5_z0_11, qrshrun_z22_z16_15.
- The expected assembly patterns center on sqrshrun, mov.

## Control flow
- Control flow is declarative rather than algorithmic: the file is a straight sequence of comment-delimited expectations followed by one macro invocation per test case.
- The x2 narrow files have no runtime path split either; the notable control split is in the DejaGNU directives, which assemble only when SVE2.1 asm is accepted and otherwise fall back to compile-only coverage.
- `check-function-bodies` is the terminal oracle, so success depends on the compiled function body matching the regex-like asm block immediately above each macro call.

## Dependencies
- The direct source dependency is "test_sve_acle.h", which supplies the `TEST_*` macros, operand naming conventions, and `CHECK_ASM` plumbing used by every case.
- DejaGNU directives in this file are { dg-do assemble { target aarch64_asm_sve2p1_ok } }, { dg-do compile { target { ! aarch64_asm_sve2p1_ok } } }, { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- Target-specific requirements are encoded with #pragma GCC target "+sve2p1", #pragma GCC target "+sme2".

## Integration points
- The file sits at the integration boundary between ACLE front-end intrinsic parsing, overload resolution between typed and overloaded forms, and AArch64 backend instruction selection.
- It also integrates with the testsuite's function-body matcher, which treats the adjacent asm comments as the expected contract for the compiler output.
- The x2 cases additionally integrate target-feature gating, since the source wants SVE2.1 syntax and optionally SME2 when `STREAMING_COMPATIBLE` is defined.

## Risks
- The narrowing families are sensitive to off-by-one immediate acceptance, wrong bottom-vs-top half placement, and dropping the rounding or unsigned-saturating part of the contract.
- Across all families, the regex-style asm matcher can fail either because code generation regressed semantically or because innocuous register-allocation differences escaped the allowed alternatives in the comment blocks.

## Test/build signals
- Build/test mode is declared by { dg-do assemble { target aarch64_asm_sve2p1_ok } }, { dg-do compile { target { ! aarch64_asm_sve2p1_ok } } }, { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The file defines 5 asm body checks, with representative cases qrshrun_z0_z0_1, qrshrun_z0_z6_16, qrshrun_z0_z29_13, qrshrun_z5_z0_11, qrshrun_z22_z16_15.
- Passing output must contain the expected opcode family: sqrshrun, mov.
- Feature gating is explicit via #pragma GCC target "+sve2p1", #pragma GCC target "+sme2" and, when present in the source, the `STREAMING_COMPATIBLE` conditional around `+sme2`.
