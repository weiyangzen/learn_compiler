# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-attr-reproducible-5.c

## Purpose
Test C23 reproducible attribute: composite type on ?:. This is a runtime-backed `c23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: `attribute introspection through `__builtin_has_attribute``, `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `f1`, `f2`, `f3`, `abort`, `foo`, `__builtin_has_attribute`, `bar`, `baz`, `qux`, `main`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. The test is linked with additional source companions: `c23-attr-reproducible-5-aux.c`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`. Execution or semantic checks rely on external entry points and builtins including `abort`, `__builtin_has_attribute`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c23` semantics. The additional source list turns the test into a multi-translation-unit scenario rather than a standalone parser probe.

## Risks
Cross-file fixtures introduce coupling: editing the helper file can silently alter multiple tests at once.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c23 -pedantic-errors`.
- Additional sources: `c23-attr-reproducible-5-aux.c`.
- Runtime entry point present: `main`.
