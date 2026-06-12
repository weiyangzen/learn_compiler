# Research: sources/gcc/gcc/testsuite/gcc.dg/pic-macro-define.c

## Purpose
Simple run test that compilation with `-fPIC` visibly defines `__PIC__`.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `run`-, link-, or run-oriented.

## Dependencies
- Key harness options: `-fPIC`.
- Harness prerequisites: `/* { dg-require-effective-target fpic } */`.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.

## Risks
- Coverage is target-dependent, so a change in effective-target logic can hide or surface failures without any source change.

## Test/Build Signals
- Harness mode: `run`.
