# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/constants.c

## Purpose
N1150 6: Constants.

## Important APIs/Data Structures
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
Minimal compile-time test with no meaningful runtime logic; coverage comes from successful translation of the declarations and expressions in this file.

## Dependencies
- DejaGnu mode: compile }.

## Integration Points
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Harness action: compile }.
