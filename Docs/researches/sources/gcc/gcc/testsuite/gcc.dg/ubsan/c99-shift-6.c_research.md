# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/c99-shift-6.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It exercises sanitizer insertion, runtime error reporting, or optimizer interaction around undefined-behavior checks.

## Important APIs/data structures
Defined functions or entrypoints: `main`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Volatile state appears in the source, so over-aggressive optimization could erase required side effects.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=shift -fsanitize-recover=shift-exponent -fno-sanitize-recover=shift-base -w -std=c99"`; `dg-output`: `"shift exponent 129 is too large for \[^\n\r]*-bit type 'int'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*shift exponent 130 is too large for \[^\n\r]*-bit type 'int'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*left shift of negative value -42\[^\n\r]*(\n|\r\n|\r)"`.
