# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-5.c

## Purpose
- Test flexible array member-like arrays. Normal flexible array members are tested in bounds-1.c. Test non-strict mode.

## Important APIs/data structures
- `Functions`: fn1, fn2, fn3, fn4, fn5, main.
- `Types/data`: tagged types: S, T, U.
- `Low-level hooks`: attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls fn1, fn2, fn3, fn4, fn5.
- `Internal flow`: helper routines such as fn1, fn2, fn3, fn4, fn5 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds -Wall -Wextra -Wno-unused -Wno-array-bounds"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 8 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 114 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds -Wall -Wextra -Wno-unused -Wno-array-bounds".
- `Harness signals`: 8 `dg-output` expectation(s).
