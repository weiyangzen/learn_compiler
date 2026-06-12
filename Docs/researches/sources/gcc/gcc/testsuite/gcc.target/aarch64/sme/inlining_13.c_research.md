# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/inlining_13.c

## Purpose
front-end inlining legality test across streaming and ZA-state attributes.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `svzero_za`.
- Attribute surface: `inout("za"), arm::streaming_compatible`, `always_inline`.

## Control Flow
- Control flow is secondary to front-end validation: the functions exist mainly to trigger or suppress specific diagnostics during parsing, inlining, or type checking.

## Dependencies
- Includes: `arm_sme.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- Diagnostic integration: the source is wired to exact expected diagnostics such as `call_svzero () [[arm::inout("za"), arm::streaming_compatible]] // { dg-error "inlining failed" }`.
- External call surface: `__attribute__`, `inout`.

## Risks
- This file is sensitive to wording and timing of diagnostics; front-end refactors can make the test fail even when semantics are still mostly correct.
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Compiler options: `/* { dg-options "" } */`.
- Expected errors: 1 line(s) annotated with `dg-error`, so a successful test run requires the front end to reject the marked constructs.
