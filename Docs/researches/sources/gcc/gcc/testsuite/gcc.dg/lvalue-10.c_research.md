# Research: sources/gcc/gcc/testsuite/gcc.dg/lvalue-10.c

## Purpose
This testcase is compiled to probe GCC behavior around `lvalue-10.c`. It captures a front-end parsing or semantic corner case rather than implementing meaningful application logic.

## Important APIs/Data Structures
- top-level declaration `struct S;`
- top-level declaration `extern struct S var;`
- top-level declaration `extern struct S *vp;`

## Control Flow
- Control flow is deliberately small so the compiler feature under test dominates the observable behavior.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-std=c11 -pedantic-errors" }`, which enables the pass, dump stream, or target mode under test.
- External objects `var`, `vp` are supplied outside this file and shape linkage assumptions.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- Because the testcase is intentionally tiny, small optimizer CFG changes can accidentally stop triggering the exact condition the test was written for.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-std=c11 -pedantic-errors" }`.
