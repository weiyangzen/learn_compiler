# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/inlining_6.c

## Purpose
front-end inlining legality test across streaming and ZA-state attributes.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `volatile`.
- Attribute surface: `inout("za")`, `new("za")`, `always_inline`.

## Control Flow
- Control flow is secondary to front-end validation: the functions exist mainly to trigger or suppress specific diagnostics during parsing, inlining, or type checking.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- Diagnostic integration: the source is wired to exact expected diagnostics such as `new_callee () {} // { dg-error "inlining failed" }`, `new_asm_callee () { asm volatile ("" ::: "za"); } // { dg-error "inlining failed" }`.
- External call surface: `__attribute__`, `inout`, `new`.
- Backend/runtime hooks under test: `callee`.

## Risks
- This file is sensitive to wording and timing of diagnostics; front-end refactors can make the test fail even when semantics are still mostly correct.
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Compiler options: `/* { dg-options "" } */`.
- Expected errors: 3 line(s) annotated with `dg-error`, so a successful test run requires the front end to reject the marked constructs.
