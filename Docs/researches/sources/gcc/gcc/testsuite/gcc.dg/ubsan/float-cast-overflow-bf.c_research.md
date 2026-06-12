# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/float-cast-overflow-bf.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on signed bit-field. (-1, 0) is valid..

## Important APIs/data structures
Defined functions or entrypoints: `main`. Relevant macros: `CHECK_BOUNDARY`. Important called APIs: `CHECK_BOUNDARY`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output. Preprocessor-visible hooks include `CHECK_BOUNDARY`.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Volatile state appears in the source, so over-aggressive optimization could erase required side effects.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=float-cast-overflow"`; `dg-output`: `" -2.5 is outside the range of representable values of type\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]* -2 is outside the range of representable values of type\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]* 1 is outside the range of representable values of type\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]* 1.5 is outside the range of representable values of type\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]* 2 is outside the range of representable values of type\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]* 2.5 is outside the range of representable values of type\[^\n\r]*(\n|\r\n|\r)"`.
