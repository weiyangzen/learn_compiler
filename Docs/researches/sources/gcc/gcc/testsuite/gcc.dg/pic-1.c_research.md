# Research: sources/gcc/gcc/testsuite/gcc.dg/pic-1.c

## Purpose
Confirms that `-fpic` defines `__PIC__` as 1 and leaves `__PIE__` unset on applicable targets.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `compile`-, link-, or run-oriented.

## Dependencies
- Key harness options: `-fpic`.
- Harness prerequisites: `/* { dg-require-effective-target fpic } */`.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.

## Risks
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.

## Test/Build Signals
- Harness mode: `compile`.
