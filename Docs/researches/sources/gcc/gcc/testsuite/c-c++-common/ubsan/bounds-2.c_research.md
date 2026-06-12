# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-2.c

## Purpose
- Test runtime errors.

## Important APIs/data structures
- `Functions`: foo_5, fn_p, fn1, fn2, fn3, fn4, fn5, fn6.
- `Types/data`: tagged types: S, T.
- `Low-level hooks`: builtins __builtin_abort, attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls fn1, fn2, fn3, fn4, fn5, fn6, fn7, fn8, and 4 more.
- `Internal flow`: `fn3` -> fn_p; `fn4` -> foo_5.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds -Wall -Wextra -Wno-unused -Wno-array-bounds -Wno-uninitialized", dg-options "-fsanitize=bounds -Wall -Wextra -Wno-unused -Wno-array-bounds -Wno-uninitialized -Wno-volatile" { target c++ }`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 14 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 169 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds -Wall -Wextra -Wno-unused -Wno-array-bounds -Wno-uninitialized", dg-options "-fsanitize=bounds -Wall -Wextra -Wno-unused -Wno-array-bounds -Wno-uninitialized -Wno-volatile" { target c++ }.
- `Harness signals`: 14 `dg-output` expectation(s).
