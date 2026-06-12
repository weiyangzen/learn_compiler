# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-6.c

## Purpose
- Test off-by-one.

## Important APIs/data structures
- `Functions`: main.
- `Types/data`: tagged types: S, U.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds -Wall -Wextra -Wno-array-bounds"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 6 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 38 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds -Wall -Wextra -Wno-array-bounds".
- `Harness signals`: 6 `dg-output` expectation(s).
