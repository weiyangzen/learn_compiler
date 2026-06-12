# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-imaginary-constants-3.c

## Purpose
Test that imaginary constants are diagnosed in C23 mode: -pedantic. This is a runtime-backed `c23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: `IEC 60559 `_FloatN` and `_FloatNx` types`, `runtime failure signaling via `__builtin_abort``, `complex arithmetic and type rules`.
- Key functions or symbols touched by the file: `main`.
- Important macros, constants, or builtins referenced directly in source: `JF32`, `JF64`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Target availability gates are explicit: `float32`, `float32x`, `float64`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic`, `dg-add-options:float32`, `dg-add-options:float64`, `dg-add-options:float32x`. Execution or semantic checks rely on external entry points and builtins including `__builtin_abort`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 12 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression. Feature availability is target-sensitive, especially for `_FloatN` families and floating environment support, so backend capability drift can change reachability. Runtime floating-point checks may depend on representation details, evaluation order, or host/libm behavior rather than syntax alone.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c23 -pedantic`.
- Effective-target option bundles: `float32`, `float64`, `float32x`.
- Target gates: `float32`, `float32x`, `float64`.
- Diagnostic contract: 12 warning annotations.
- Runtime entry point present: `main`.
