# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/object-size-9.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It exercises sanitizer insertion, runtime error reporting, or optimizer interaction around undefined-behavior checks.

## Important APIs/data structures
Defined functions or entrypoints: `baz`, `main`. Named data structures include structs `T`. Compiler attributes exercised: `aligned(4096`. Important called APIs: `aligned`.

## Control flow
The primary definitions are `baz`, `main`. `main` is the harness entrypoint.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Attribute handling is significant here; changes around `aligned(4096` could alter the result.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=undefined"`; `dg-output`: `"load of address \[^\n\r]* with insufficient space for an object of type 'char'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*note: pointer points here\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*\\^"`.
