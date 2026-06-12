# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/bounds-3.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on pR sanitizer/70875.

## Important APIs/data structures
Defined functions or entrypoints: `foo`, `main`. Named data structures include structs `S`.

## Control flow
The primary definitions are `foo`, `main`. `main` is the harness entrypoint.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=bounds -fno-sanitize-recover=bounds"`; `dg-output`: `"index 2 out of bounds for type 'S \\\[2\\\]'"`.
