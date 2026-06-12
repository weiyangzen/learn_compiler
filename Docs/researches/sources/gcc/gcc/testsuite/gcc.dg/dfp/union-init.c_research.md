# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/union-init.c

## Purpose
Cast to union is a GNU C extension.

## Important APIs/Data Structures
- Data structures: union u, union n
- Decimal types under test: _Decimal128, _Decimal64

## Control Flow
Minimal compile-time test with no meaningful runtime logic; coverage comes from successful translation of the declarations and expressions in this file.

## Dependencies
- Includes: dfp-dbg.h.

## Integration Points
- Consumes in-manifest helper/source fixtures: dfp-dbg.h.
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Build signal is simple successful compilation under the stated options.
