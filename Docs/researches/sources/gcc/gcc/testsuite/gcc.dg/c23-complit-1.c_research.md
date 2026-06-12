# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-complit-1.c

## Purpose
Test storage duration of compound literals in parameter lists for C23. This is a runtime-backed `c23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Key functions or symbols touched by the file: `abort`, `exit`, `f`, `fp`, `g`, `main`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`. Execution or semantic checks rely on external entry points and builtins including `abort`, `exit`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c23` semantics.

## Risks
The main risk is shallow positive coverage: successful compilation alone may not catch subtler optimizer or ABI regressions outside the exercised syntax path.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c23 -pedantic-errors`.
- Runtime entry point present: `main`.
