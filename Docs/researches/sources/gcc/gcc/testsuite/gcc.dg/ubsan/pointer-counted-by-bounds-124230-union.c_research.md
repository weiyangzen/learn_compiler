# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/pointer-counted-by-bounds-124230-union.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on test the attribute counted_by for pointer fields and its usage in bounds sanitizer..

## Important APIs/data structures
Defined functions or entrypoints: `cleanup`, `main`. Named data structures include structs `annotated`, `nested_annotated`, unions `A`. Relevant macros: `PTR_TYPE`. Compiler attributes exercised: `counted_by (b`, `__noinline__`. Important called APIs: `counted_by`, `setup`, `malloc`, `free`.

## Control flow
The primary definitions are `cleanup`, `main`. `main` is the harness entrypoint.

## Dependencies
Direct includes: `<stdlib.h>`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output. Preprocessor-visible hooks include `PTR_TYPE`.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Attribute handling is significant here; changes around `counted_by (b`, `__noinline__` could alter the result.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=bounds"`; `dg-output`: `"index 10 out of bounds for type 'A \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 11 out of bounds for type 'A \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`.
