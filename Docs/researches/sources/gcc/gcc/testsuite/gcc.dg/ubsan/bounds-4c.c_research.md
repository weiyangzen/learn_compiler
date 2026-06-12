# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/bounds-4c.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on pR sanitizer/108894.

## Important APIs/data structures
The main external surface comes from includes such as `"bounds-4.c"`.

## Control flow
Control flow is intentionally tiny so the file isolates one syntactic or optimization issue.

## Dependencies
Direct includes: `"bounds-4.c"`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=bounds -fsanitize-recover=bounds -fstrict-flex-arrays=2"`; `dg-output`: `"index 15 out of bounds for type 'int \\\[15\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 1 out of bounds for type 'int \\\[1\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 2 out of bounds for type 'int \\\[2\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 0 out of bounds for type 'int \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 16 out of bounds for type 'int \\\[15\\\]'"`.
