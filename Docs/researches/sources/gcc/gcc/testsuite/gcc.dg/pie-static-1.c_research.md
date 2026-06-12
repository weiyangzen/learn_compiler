# Research: sources/gcc/gcc/testsuite/gcc.dg/pie-static-1.c

## Purpose
Runtime test for static PIE linking with `-static -fpie -pie` in one option order.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `run`-, link-, or run-oriented.

## Dependencies
- Key harness options: `-static -fpie -pie`.
- Harness prerequisites: `/* { dg-require-effective-target static } */`; `/* { dg-require-effective-target pie } */`.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.

## Risks
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.

## Test/Build Signals
- Harness mode: `run`.
