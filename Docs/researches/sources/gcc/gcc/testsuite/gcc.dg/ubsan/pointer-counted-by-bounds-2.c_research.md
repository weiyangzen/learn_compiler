# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/pointer-counted-by-bounds-2.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on test the attribute counted_by for pointer fields and its usage in bounds sanitizer combined with VLA..

## Important APIs/data structures
Defined functions or entrypoints: `main`. Named data structures include structs `foo`. Compiler attributes exercised: `__noinline__`, `counted_by(n`. Important called APIs: `setup_and_test_vla`, `int`, `counted_by`, `malloc`, `free`, `setup_and_test_vla_1`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint.

## Dependencies
Direct includes: `<stdlib.h>`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Attribute handling is significant here; changes around `__noinline__`, `counted_by(n` could alter the result.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=bounds"`; `dg-output`: `"index 11 out of bounds for type 'int \\\[\\\*\\\]\\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 20 out of bounds for type 'int \\\[\\\*\\\]\\\[\\\*\\\]\\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 11 out of bounds for type 'int \\\[\\\*\\\]\\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 10 out of bounds for type 'int \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`.
