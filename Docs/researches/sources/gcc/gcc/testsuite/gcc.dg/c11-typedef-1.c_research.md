# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-typedef-1.c

## Purpose
Test typedef redeclaration in C11. C11 permits typedefs to be redeclared to the same type, but not to. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Included headers or local fixtures: `<limits.h>`.
- Key functions or symbols touched by the file: `F`, `G`, `F2`, `f`, `FN`, `FN2`, `VF`.
- Named data structures: `enum e`, `struct s`.
- Important macros, constants, or builtins referenced directly in source: `TI2`, `INT_MAX`, `FN2`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
Headers or local include files: `<limits.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics. Diagnostic matching is part of the contract via 12 expected error annotations, 12 context message annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11 -pedantic-errors`.
- Includes: `<limits.h>`.
- Diagnostic contract: 12 error annotations, 12 message annotations.
