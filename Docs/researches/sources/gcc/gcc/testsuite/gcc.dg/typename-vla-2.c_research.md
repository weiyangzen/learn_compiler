# Research: sources/gcc/gcc/testsuite/gcc.dg/typename-vla-2.c

## Purpose
This file is a C front-end VLA-in-type-name regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It isolates a small front-end, middle-end, or sanitizer behavior that previously regressed.

## Important APIs/data structures
Defined functions or entrypoints: `f`, `main`. Builtin interfaces touched: `__builtin_abort`. Important called APIs: `char`, `__builtin_abort`.

## Control flow
The primary definitions are `f`, `main`. `main` is the harness entrypoint. Conditional branches distinguish expected and regressed compiler behavior. Failure is reported by `abort`/`__builtin_abort`, so runtime mode is self-checking.

## Dependencies
Builtin support relied upon: `__builtin_abort`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans.

## Risks
Builtin folding and expansion participate in the behavior under test, so middle-end rewrites can invalidate the oracle.

## Test/build signals
The main signal is whether the testcase compiles or runs under the configured harness mode.
