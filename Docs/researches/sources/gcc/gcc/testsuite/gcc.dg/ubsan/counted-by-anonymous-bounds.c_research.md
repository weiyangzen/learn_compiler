# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/counted-by-anonymous-bounds.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on testing the attribute counted_by for anonymous structures as the top-level type and as the type for an unnamed field..

## Important APIs/data structures
Defined functions or entrypoints: `main`. Named data structures include structs `s`. Compiler attributes exercised: `counted_by (a`. Builtin interfaces touched: `__builtin_malloc`. Important called APIs: `counted_by`, `typeof`, `__builtin_malloc`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint.

## Dependencies
Builtin support relied upon: `__builtin_malloc`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Attribute handling is significant here; changes around `counted_by (a` could alter the result. Builtin folding and expansion participate in the behavior under test, so middle-end rewrites can invalidate the oracle.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-O2 -fsanitize=bounds"`; `dg-output`: `"index 11 out of bounds for type 'char \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 22 out of bounds for type 'char \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`.
