# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-noreturn-2.c

## Purpose
Test C11 _Noreturn.  Test valid code using stdnoreturn.h. This is a runtime-backed `c11` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: `C11 `_Noreturn` function specifier`.
- Included headers or local fixtures: `<stdnoreturn.h>`.
- Key functions or symbols touched by the file: `strcmp`, `exit`, `abort`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe. In this file, preprocessor conditionals gate the pass/fail result.

## Dependencies
Headers or local include files: `<stdnoreturn.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`. Execution or semantic checks rely on external entry points and builtins including `exit`, `abort`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c11` semantics. Diagnostic matching is part of the contract via 6 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c11 -pedantic-errors`.
- Includes: `<stdnoreturn.h>`.
- Diagnostic contract: 6 warning annotations.
- Runtime entry point present: `main`.
