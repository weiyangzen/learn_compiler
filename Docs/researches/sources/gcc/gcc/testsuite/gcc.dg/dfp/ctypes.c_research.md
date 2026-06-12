# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/ctypes.c

## Purpose
N1150 3: Decimal floating types. Test for the existence of the types.

## Important APIs/Data Structures
- Macros: ARRAY_SIZE
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
Minimal compile-time test with no meaningful runtime logic; coverage comes from successful translation of the declarations and expressions in this file.

## Dependencies
- DejaGnu mode: compile }.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Harness action: compile }.
