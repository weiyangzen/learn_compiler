# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-float-6.c

## Purpose
Test SNAN macros. This is a runtime-backed `c23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: `C generic selection dispatch`, ``<float.h>` floating-point limit and format macros`.
- Included headers or local fixtures: `<float.h>`.
- Key functions or symbols touched by the file: `abort`, `exit`, `main`, `_Generic`.
- Important macros, constants, or builtins referenced directly in source: `FLT_SNAN`, `DBL_SNAN`, `LDBL_SNAN`.
- GCC builtins referenced explicitly: `__builtin_isnan`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe. In this file, preprocessor conditionals gate the pass/fail result.

## Dependencies
Headers or local include files: `<float.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `-fsignaling-nans`, `dg-add-options:ieee`. Execution or semantic checks rely on external entry points and builtins including `abort`, `exit`, `__builtin_isnan`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c23` semantics.

## Risks
Runtime floating-point checks may depend on representation details, evaluation order, or host/libm behavior rather than syntax alone.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c23 -pedantic-errors -fsignaling-nans`.
- Effective-target option bundles: `ieee`.
- Includes: `<float.h>`.
- Runtime entry point present: `main`.
