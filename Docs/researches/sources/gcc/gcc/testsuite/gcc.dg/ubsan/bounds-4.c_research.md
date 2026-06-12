# Research: sources/gcc/gcc/testsuite/gcc.dg/ubsan/bounds-4.c

## Purpose
This file is an UndefinedBehaviorSanitizer regression test in GCC's `gcc.dg` testsuite. It is exercised in `run` mode. It is centered on pR sanitizer/108894.

## Important APIs/data structures
Defined functions or entrypoints: `main`. Named data structures include structs `A`, `B`, `C`, `D`, `E`, `F`, `G`. Compiler attributes exercised: `noipa`. Builtin interfaces touched: `__builtin_memset`, `__builtin_abort`. Important called APIs: `foo`, `bar`, `baz`, `qux`, `corge`, `freddy`, `garply`, `waldo`, `__builtin_memset`, `__builtin_abort`.

## Control flow
The primary definitions are `main`. `main` is the harness entrypoint. Conditional branches distinguish expected and regressed compiler behavior. Failure is reported by `abort`/`__builtin_abort`, so runtime mode is self-checking.

## Dependencies
Builtin support relied upon: `__builtin_memset`, `__builtin_abort`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success requires the built program to execute its embedded oracle without aborting and, when specified, to match expected runtime output.

## Risks
Sanitizer tests are exposed to both front-end diagnostics and runtime instrumentation details, so wording or lowering changes can break expectations. Attribute handling is significant here; changes around `noipa` could alter the result. Builtin folding and expansion participate in the behavior under test, so middle-end rewrites can invalidate the oracle.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `run`; `dg-options`: `"-fsanitize=bounds -fsanitize-recover=bounds"`; `dg-output`: `"index 15 out of bounds for type 'int \\\[15\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 0 out of bounds for type 'int \\\[\\\*\\\]'\[^\n\r]*(\n|\r\n|\r)"`, `"\[^\n\r]*index 16 out of bounds for type 'int \\\[15\\\]'"`.
