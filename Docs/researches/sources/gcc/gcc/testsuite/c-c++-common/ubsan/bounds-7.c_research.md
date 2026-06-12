# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-7.c

## Purpose
- Test negative bounds.

## Important APIs/data structures
- `Functions`: fn1, fn2, fn3, main.
- `Types/data`: tagged types: S.
- `Low-level hooks`: attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls fn1, fn2, fn3.
- `Internal flow`: helper routines such as fn1, fn2, fn3 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 4 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 55 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds".
- `Harness signals`: 4 `dg-output` expectation(s).
