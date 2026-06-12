# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-bool-1.c

## Purpose
Test macro expansions in <stdbool.h> in C23. This is a runtime-backed `c23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: `C generic selection dispatch`.
- Included headers or local fixtures: `<stdbool.h>`.
- Key functions or symbols touched by the file: `str`, `exit`, `strcmp`, `main`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch. In this file, preprocessor conditionals gate the pass/fail result.

## Dependencies
Headers or local include files: `<stdbool.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`. Execution or semantic checks rely on external entry points and builtins including `exit`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c23` semantics.

## Risks
The main risk is shallow positive coverage: successful compilation alone may not catch subtler optimizer or ABI regressions outside the exercised syntax path.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c23 -pedantic-errors`.
- Includes: `<stdbool.h>`.
- Runtime entry point present: `main`.
