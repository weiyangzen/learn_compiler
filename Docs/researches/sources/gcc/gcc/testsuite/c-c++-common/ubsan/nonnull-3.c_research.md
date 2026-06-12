# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/nonnull-3.c

## Purpose
- UBSan test case focused on `undefined` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: foo, bar, main.
- `Low-level hooks`: builtins __builtin_memset, attributes returns_nonnull, nonnull (1, 3.

## Control flow
- `main` drives the test and directly calls foo.
- `Internal flow`: helper routines such as foo, bar encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=undefined -fno-sanitize-recover=undefined"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 expected runtime output pattern(s), an expected failing outcome.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 37 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined -fno-sanitize-recover=undefined".
- `Harness signals`: 1 `dg-output` expectation(s), `dg-shouldfail` is set.
