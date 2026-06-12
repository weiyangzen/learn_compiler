# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/inlining_3.c

## Purpose
front-end inlining legality test across streaming and ZA-state attributes.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`.
- Attribute surface: `streaming_compatible`, `streaming`, `locally_streaming`, `always_inline`.

## Control Flow
- Control flow is secondary to front-end validation: the functions exist mainly to trigger or suppress specific diagnostics during parsing, inlining, or type checking.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- Diagnostic integration: the source is wired to exact expected diagnostics such as `s_asm_callee () [[arm::streaming]] { asm (""); } // { dg-error "inlining failed" }`, `sc_ls_asm_callee () [[arm::streaming_compatible]] { asm (""); } // { dg-error "inlining failed" }`.
- External call surface: `__attribute__`.
- Backend/runtime hooks under test: `callee`.

## Risks
- This file is sensitive to wording and timing of diagnostics; front-end refactors can make the test fail even when semantics are still mostly correct.

## Test/Build Signals
- Compiler options: `/* { dg-options "" } */`.
- Expected errors: 3 line(s) annotated with `dg-error`, so a successful test run requires the front end to reject the marked constructs.
