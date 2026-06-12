# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-float-4.c

## Purpose
Test infinity and NaN macros not defined for C11. This is a preprocessing-only `c11` test, so the source is validating macro exposure, conditional expressions, or keyword availability before code generation starts.

## Important APIs/Data Structures
- Language or library features under test: ``<float.h>` floating-point limit and format macros`.
- Included headers or local fixtures: `<float.h>`.
- Important macros, constants, or builtins referenced directly in source: `INFINITY`, `NAN`, `FLT_SNAN`, `DBL_SNAN`, `LDBL_SNAN`.

## Control Flow
The file is consumed as a preprocessing test: directive expansion and conditional compilation determine success, and no object code or runtime path is required. In this file, preprocessor conditionals gate the pass/fail result.

## Dependencies
Headers or local include files: `<float.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do preprocess` and is intentionally bound to `c11` semantics.

## Risks
Preprocessing-only coverage proves macro presence and conditional behavior but usually does not validate final runtime values or code generation.

## Test/Build Signals
- Primary mode: `preprocess`.
- Declared options: `-std=c11 -pedantic-errors`.
- Includes: `<float.h>`.
