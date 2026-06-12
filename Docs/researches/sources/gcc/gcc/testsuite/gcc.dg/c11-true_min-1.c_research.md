# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-true_min-1.c

## Purpose
Test that the smallest positive value is not 0. This needs to be true. This is a runtime-backed `c11` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: ``<float.h>` floating-point limit and format macros`, `runtime failure signaling via `__builtin_abort``.
- Included headers or local fixtures: `<float.h>`.
- Key functions or symbols touched by the file: `main`.
- Important macros, constants, or builtins referenced directly in source: `FLT_TRUE_MIN`, `DBL_TRUE_MIN`, `LDBL_TRUE_MIN`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe.

## Dependencies
Headers or local include files: `<float.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`. Execution or semantic checks rely on external entry points and builtins including `__builtin_abort`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c11` semantics.

## Risks
Runtime floating-point checks may depend on representation details, evaluation order, or host/libm behavior rather than syntax alone.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c11`.
- Includes: `<float.h>`.
- Runtime entry point present: `main`.
