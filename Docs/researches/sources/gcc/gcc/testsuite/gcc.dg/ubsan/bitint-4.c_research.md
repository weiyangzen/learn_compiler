# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/bitint-4.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on pR sanitizer/113092.

## Important APIs/data structures
Defined functions or entrypoints: `main`. Important called APIs: `_BitInt`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Volatile state appears in the source, so over-aggressive optimization could erase required side effects.

## Test/build signals
Key DejaGnu and build signals are `dg-options`: `"-fsanitize=shift -fsanitize-recover=shift"`; `dg-output`: `"shift exponent \[0-9a-fx]* is too large for \[0-9]*-bit type 'int'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*shift exponent \[0-9a-fx]* is too large for \[0-9]*-bit type 'int'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*shift exponent \[0-9a-fx-]* is negative\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*shift exponent \[0-9a-fx-]* is negative"`.
