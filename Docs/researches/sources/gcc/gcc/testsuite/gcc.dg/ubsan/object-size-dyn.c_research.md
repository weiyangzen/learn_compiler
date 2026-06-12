# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/object-size-dyn.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It exercises sanitizer insertion, runtime error reporting, or optimizer interaction around undefined-behavior checks.

## Important APIs/data structures
Defined functions or entrypoints: `main`. Compiler attributes exercised: `noinline`. Builtin interfaces touched: `__builtin_printf`, `__builtin_calloc`, `__builtin_free`, `__builtin_alloca`. Important called APIs: `dyn`, `__builtin_printf`, `fflush`, `__builtin_calloc`, `__builtin_free`, `off`, `__builtin_alloca`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint.

## Dependencies
Direct includes: `<stdio.h>`. Builtin support relied upon: `__builtin_printf`, `__builtin_calloc`, `__builtin_free`, `__builtin_alloca`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Attribute handling is significant here; changes around `noinline` could alter the result. Builtin folding and expansion participate in the behavior under test, so middle-end rewrites can invalidate the oracle.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=undefined"`; `dg-output`: `"load of address \[^\n\r]* with insufficient space for an object of type 'int'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*note: pointer points here\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*\\^\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*load of address \[^\n\r]* with insufficient space for an object of type 'char'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*\\^"`.
