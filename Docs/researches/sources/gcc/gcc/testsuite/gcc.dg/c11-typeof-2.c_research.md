# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-typeof-2.c

## Purpose
Test GNU extensions __typeof__ and __typeof_unqual__.  Valid code. This is a runtime-backed `c11` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: `atomic-qualified types and `<stdatomic.h>` contracts`.
- Key functions or symbols touched by the file: `fci`, `fai`, `abort`, `exit`, `not_defined`, `__typeof`.

## Control Flow
The file is run after compilation, so runtime behavior is part of the oracle even if helper functions carry most of the logic. Failure is reported through `abort` or `__builtin_abort`, making the test a strict pass/fail probe.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`. Execution or semantic checks rely on external entry points and builtins including `abort`, `exit`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c11` semantics.

## Risks
The main risk is shallow positive coverage: successful compilation alone may not catch subtler optimizer or ABI regressions outside the exercised syntax path.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c11 -pedantic-errors`.
