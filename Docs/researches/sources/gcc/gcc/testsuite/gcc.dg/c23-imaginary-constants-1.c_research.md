# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-imaginary-constants-1.c

## Purpose
Test that imaginary constants are diagnosed in C23 mode: -pedantic. This is a runtime-backed `c23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: `runtime failure signaling via `__builtin_abort``, `complex arithmetic and type rules`.
- Key functions or symbols touched by the file: `main`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic`. Execution or semantic checks rely on external entry points and builtins including `__builtin_abort`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 12 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression. Runtime floating-point checks may depend on representation details, evaluation order, or host/libm behavior rather than syntax alone.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c23 -pedantic`.
- Diagnostic contract: 12 warning annotations.
- Runtime entry point present: `main`.
