# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-9.c

## Purpose
- Limit this to known non-strict alignment targets.

## Important APIs/data structures
- `Functions`: foo, main.
- `Types/data`: tagged types: S.
- `Low-level hooks`: builtins __builtin_memset, attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls foo.
- `Internal flow`: helper routines such as foo encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-O2 -fsanitize=alignment -fsanitize-recover=alignment"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 2 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 22 source line(s) in this file.
- `Options`: dg-options "-O2 -fsanitize=alignment -fsanitize-recover=alignment".
- `Harness signals`: 2 `dg-output` expectation(s).
