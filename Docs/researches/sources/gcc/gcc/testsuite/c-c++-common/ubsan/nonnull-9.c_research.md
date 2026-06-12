# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/nonnull-9.c

## Purpose
- UBSan test case focused on `nonnull-attribute` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: foo, bar, main.
- `Low-level hooks`: attributes noipa, nonnull_if_nonzero (1, 4, 7, nonnull (3), nonnull_if_nonzero (5, 2, 6, noipa.

## Control flow
- `main` drives the test and directly calls foo, bar.
- `Internal flow`: `bar` -> foo.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=nonnull-attribute"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 6 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 42 source line(s) in this file.
- `Options`: dg-options "-fsanitize=nonnull-attribute".
- `Harness signals`: 6 `dg-output` expectation(s).
