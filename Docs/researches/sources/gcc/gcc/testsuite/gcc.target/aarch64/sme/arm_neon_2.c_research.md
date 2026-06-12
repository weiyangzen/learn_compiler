# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/arm_neon_2.c

## Purpose
negative compile-time compatibility test for NEON intrinsics inside SME-attributed functions.

## Important APIs/Data Structures
- Key intrinsics/builtins: `vhaddq_s32`.
- Attribute surface: `streaming_compatible`.

## Control Flow
- Control flow is secondary to front-end validation: the functions exist mainly to trigger or suppress specific diagnostics during parsing, inlining, or type checking.

## Dependencies
- Includes: `arm_neon.h`.
- The testcase also leans on SVE or NEON type definitions to stress interactions between SME mode switching and other vector ABIs.

## Integration Points
- Diagnostic integration: the source is wired to exact expected diagnostics such as `// { dg-error {inlining failed.*'vhaddq_s32'} "" { target *-*-* } 0 }`.

## Risks
- This file is sensitive to wording and timing of diagnostics; front-end refactors can make the test fail even when semantics are still mostly correct.

## Test/Build Signals
- Compiler options: `// { dg-options "" }`.
- Expected errors: 1 line(s) annotated with `dg-error`, so a successful test run requires the front end to reject the marked constructs.
