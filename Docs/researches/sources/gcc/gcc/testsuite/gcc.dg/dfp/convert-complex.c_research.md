# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-complex.c

## Purpose
N1150 5.3 Conversions between decimal floating and complex.

## Important APIs/Data Structures
- Functions/helpers: main
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
Single-entry runtime test. `main` exercises the targeted construct directly and aborts on the first unexpected value or classification result.

## Dependencies
- Compiler options: -O3.
- Includes: dfp-dbg.h.

## Integration Points
- Consumes in-manifest helper/source fixtures: dfp-dbg.h.
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Active options: -O3.
