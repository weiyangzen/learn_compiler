# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/float-constant-double.c

## Purpose
Constant float values of type double in <float.h> are suffixed with L

## Important APIs/Data Structures
- Functions/helpers: foo, _Pragma
- Decimal types under test: _Decimal64

## Control Flow
Minimal compile-time test with no meaningful runtime logic; coverage comes from successful translation of the declarations and expressions in this file.

## Dependencies
- DejaGnu mode: compile }.
- Includes: float.h.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Harness action: compile }.
