# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/pointer-counted-by-bounds-124230-float.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on test the attribute counted_by for pointer fields and its usage in bounds sanitizer..

## Important APIs/data structures
Relevant macros: `PTR_TYPE`.

## Control flow
Control flow is intentionally tiny so the file isolates one syntactic or optimization issue.

## Dependencies
Direct includes: `"pointer-counted-by-bounds-124230.c"`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output. Preprocessor-visible hooks include `PTR_TYPE`.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=bounds"`; `dg-output`: `"index 10 out of bounds for type 'float \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 11 out of bounds for type 'float \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`.
