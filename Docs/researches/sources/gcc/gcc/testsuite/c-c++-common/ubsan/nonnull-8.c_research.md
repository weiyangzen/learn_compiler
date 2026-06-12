# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/nonnull-8.c

## Purpose
- UBSan test case focused on `undefined` behavior. The file drives GCC to either emit runtime diagnostics, traps, or optimized instrumentation patterns for a narrowly scoped undefined-behavior scenario.

## Important APIs/data structures
- `Functions`: foo, bar, main.
- `Low-level hooks`: attributes noipa, nonnull_if_nonzero (1, 4, 7, nonnull (3), nonnull_if_nonzero (5, 2, 6, noipa.

## Control flow
- `main` drives the test and directly calls bar.
- `Internal flow`: `bar` -> foo.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=undefined -fno-sanitize-recover=undefined"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 33 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined -fno-sanitize-recover=undefined".
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
