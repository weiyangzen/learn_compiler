# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-7.c

## Purpose
- Limit this to known non-strict alignment targets.

## Important APIs/data structures
- `Functions`: foo, main.
- `Types/data`: tagged types: S, T, U, V.
- `Low-level hooks`: builtins __builtin_abort, attributes packed, noinline, noclone.

## Control flow
- `main` drives the test and directly calls foo.
- `Internal flow`: helper routines such as foo encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-O -fsanitize=alignment -fno-sanitize-recover=alignment -Wno-address-of-packed-member -fdump-tree-sanopt-details"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 expected runtime output pattern(s), 1 dump/assembler scan(s), an expected failing outcome.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do run` with 33 source line(s) in this file.
- `Options`: dg-options "-O -fsanitize=alignment -fno-sanitize-recover=alignment -Wno-address-of-packed-member -fdump-tree-sanopt-details".
- `Skip logic`: dg-skip-if "" { *-*-* } { "-flto -fno-fat-lto-objects" }.
- `Harness signals`: 1 `dg-output` expectation(s), 1 `dg-final` scan(s), `dg-shouldfail` is set.
