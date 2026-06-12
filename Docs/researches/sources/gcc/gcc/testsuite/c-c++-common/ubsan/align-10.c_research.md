# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-10.c

## Purpose
- Limit this to known non-strict alignment targets.

## Important APIs/data structures
- `Functions`: bar, foo, main.
- `Types/data`: tagged types: R, S, T, U, V.
- `Low-level hooks`: builtins __builtin_abort, attributes packed, noinline, noclone.

## Control flow
- `main` drives the test and directly calls foo.
- `Internal flow`: `foo` -> bar.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-O -fsanitize=alignment -fsanitize-recover=alignment -Wno-address-of-packed-member"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 2 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 40 source line(s) in this file.
- `Options`: dg-options "-O -fsanitize=alignment -fsanitize-recover=alignment -Wno-address-of-packed-member".
- `Harness signals`: 2 `dg-output` expectation(s).
