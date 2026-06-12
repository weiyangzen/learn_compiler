# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/null-13.c

## Purpose
- UBSan test case focused on `null` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: foo, bar, main.
- `Types/data`: tagged types: S, U.
- `Low-level hooks`: attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls bar.
- `Internal flow`: `bar` -> foo.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=null -fno-sanitize-recover=null -w"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 expected runtime output pattern(s), an expected failing outcome.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 38 source line(s) in this file.
- `Options`: dg-options "-fsanitize=null -fno-sanitize-recover=null -w".
- `Harness signals`: 1 `dg-output` expectation(s), `dg-shouldfail` is set.
