# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-10.c

## Purpose
- For strict, do instrument last array in a struct.

## Important APIs/data structures
- `Functions`: main.
- `Types/data`: tagged types: V.
- `Low-level hooks`: builtins __builtin_malloc.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds-strict"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 17 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds-strict".
- `Harness signals`: 1 `dg-output` expectation(s).
