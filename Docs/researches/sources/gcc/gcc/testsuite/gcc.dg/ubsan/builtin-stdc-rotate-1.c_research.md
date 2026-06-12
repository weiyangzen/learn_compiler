# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/builtin-stdc-rotate-1.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It exercises sanitizer insertion, runtime error reporting, or optimizer interaction around undefined-behavior checks.

## Important APIs/data structures
Defined functions or entrypoints: `main`. Builtin interfaces touched: `__builtin_stdc_rotate_left`, `__builtin_stdc_rotate_right`. Important called APIs: `__builtin_stdc_rotate_left`, `__builtin_stdc_rotate_right`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint.

## Dependencies
Builtin support relied upon: `__builtin_stdc_rotate_left`, `__builtin_stdc_rotate_right`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Builtin folding and expansion participate in the behavior under test, so middle-end rewrites can invalidate the oracle. Volatile state appears in the source, so over-aggressive optimization could erase required side effects.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=shift -std=c2y"`; `dg-output`: `"shift exponent -42 is negative\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*shift exponent -43 is negative"`.
