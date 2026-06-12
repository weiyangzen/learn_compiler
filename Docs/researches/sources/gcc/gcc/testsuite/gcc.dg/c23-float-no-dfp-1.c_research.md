# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-float-no-dfp-1.c

## Purpose
Test DFP macros not defined in <float.h> if no DFP support. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Included headers or local fixtures: `<float.h>`.
- Important macros, constants, or builtins referenced directly in source: `DEC32_MANT_DIG`, `DEC64_MANT_DIG`, `DEC128_MANT_DIG`, `DEC32_MIN_EXP`, `DEC64_MIN_EXP`, `DEC128_MIN_EXP`, `DEC32_MAX_EXP`, `DEC64_MAX_EXP`, `DEC128_MAX_EXP`, `DEC32_MAX`, `DEC64_MAX`, `DEC128_MAX`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature. In this file, preprocessor conditionals gate the pass/fail result.

## Dependencies
Headers or local include files: `<float.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics.

## Risks
The main risk is shallow positive coverage: successful compilation alone may not catch subtler optimizer or ABI regressions outside the exercised syntax path.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23`.
- Includes: `<float.h>`.
