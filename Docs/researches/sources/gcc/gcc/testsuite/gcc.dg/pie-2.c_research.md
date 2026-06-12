# Research: sources/gcc/gcc/testsuite/gcc.dg/pie-2.c

## Purpose
Confirms that `-fPIE` defines both `__PIC__` and `__PIE__` as 2, subject to target skips.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `compile`-, link-, or run-oriented.

## Dependencies
- Key harness options: `-fPIE`.
- Harness prerequisites: `/* { dg-require-effective-target pie } */`.
- Target gating/skip logic is part of the contract, so the report depends on feature predicates as much as on the source body itself.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.

## Risks
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.

## Test/Build Signals
- Harness mode: `compile`.
