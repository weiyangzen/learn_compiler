# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/inlining_10.c

## Purpose
front-end inlining legality test across streaming and ZA-state attributes.

## Important APIs/Data Structures
- Key intrinsics/builtins: `sve`, `svint64_t`, `void`, `vaddq_u8`, `vbslq_u8`, `svadd_x`, `svptrue_b8`, `svld1_gather_offset`, `svzero_za`, `svst1_ver_za64`.
- Attribute surface: `inout("za")`, `streaming, arm::inout("za")`, `inout("za"), arm::streaming_compatible`, `always_inline`.

## Control Flow
- Control flow is secondary to front-end validation: the functions exist mainly to trigger or suppress specific diagnostics during parsing, inlining, or type checking.

## Dependencies
- Includes: `arm_neon.h`, `arm_sme.h`.
- Target toggles: `#pragma GCC target "+sve"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.
- The testcase also leans on SVE or NEON type definitions to stress interactions between SME mode switching and other vector ABIs.

## Integration Points
- Diagnostic integration: the source is wired to exact expected diagnostics such as `call_vbsl () // { dg-error "inlining failed" }`, `call_svld1_gather () // { dg-error "inlining failed" }`.
- External call surface: `__attribute__`, `inout`.

## Risks
- This file is sensitive to wording and timing of diagnostics; front-end refactors can make the test fail even when semantics are still mostly correct.
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Compiler options: `/* { dg-options "" } */`.
- Expected errors: 3 line(s) annotated with `dg-error`, so a successful test run requires the front end to reject the marked constructs.
