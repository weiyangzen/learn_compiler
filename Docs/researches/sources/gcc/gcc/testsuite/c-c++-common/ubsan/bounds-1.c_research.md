# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-1.c

## Purpose
- Don't fail on valid uses.

## Important APIs/data structures
- `Functions`: fn_p, fn_a, foo_i, main.
- `Types/data`: tagged types: S, T, U, V.
- `Low-level hooks`: builtins __builtin_malloc, attributes noinline, noclone.

## Control flow
- `main` drives the test and directly calls fn_p, fn_a, foo_i.
- `Internal flow`: helper routines such as fn_p, fn_a, foo_i encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds -fno-sanitize-recover=bounds -Wall"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 82 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds -fno-sanitize-recover=bounds -Wall".
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
