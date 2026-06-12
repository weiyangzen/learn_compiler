# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/counted-by-anonymous-bounds-2.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on testing the attribute counted_by for anonymous structures as plan9-extensions. used in bounds sanitizer..

## Important APIs/data structures
Defined functions or entrypoints: `set_counted_by`, `setup`, `cleanup`, `main`. Named data structures include structs `ids`, `person`. Compiler attributes exercised: `counted_by (length_ad`, `counted_by (length_hb`, `counted_by (length_na`. Builtin interfaces touched: `__builtin_malloc`, `__builtin_free`. Important called APIs: `counted_by`, `__builtin_malloc`, `__builtin_free`.

## Control flow
The primary definitions are `set_counted_by`, `setup`, `cleanup`, `main`. `main` is the harness entrypoint.

## Dependencies
Builtin support relied upon: `__builtin_malloc`, `__builtin_free`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Attribute handling is significant here; changes around `counted_by (length_ad`, `counted_by (length_hb`, `counted_by (length_na` could alter the result. Builtin folding and expansion participate in the behavior under test, so middle-end rewrites can invalidate the oracle.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-O2 -fplan9-extensions -fsanitize=bounds"`; `dg-output`: `"index 12 out of bounds for type 'char \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 22 out of bounds for type 'char \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 31 out of bounds for type 'char \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`.
