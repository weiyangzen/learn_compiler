# Research: sources/gcc/gcc/testsuite/gcc.dg/pointer-array-quals-2.c

## Purpose
- This file is a compile-time type-compatibility test for qualified pointer/array forms. Its purpose is to ensure GCC reports the expected diagnostics when array decay or pointer conversions lose or mismatch qualifiers.

## Important APIs/Data Structures
- The test focuses on qualified array and pointer types, using parameter and assignment contexts to check GCC's compatibility rules.
- Expected warnings or errors are attached directly to the expressions that mix qualifiers incorrectly.

## Control Flow
- Statements are arranged to place qualified array or pointer types into incompatible contexts one by one, so semantic analysis can issue the expected diagnostics inline.

## Dependencies
- The file is mostly self-contained and relies on GCC builtins, standard syntax, or forward declarations rather than large local includes.

## Integration Points
- The main integration point is GCC front-end semantic analysis: the test feeds a source pattern to the parser/type checker and expects the listed diagnostics.

## Risks
- The main risk is brittleness: minimal tests often depend on exact diagnostics, exact dump shapes, or exact pass ordering rather than broad language behavior alone.

## Test/Build Signals
- Compilation mode is declared inline via `/* { dg-do compile } */`.
- Driver options are part of the test contract via `/* { dg-options "-std=gnu17 -pedantic-errors" } */`.
- An inline diagnostic expectation appears in `int (*x2(const int x[3][3]))[3] { return x; } /* { dg-error "pointers to arrays with different qualifiers|return discards" } */`.
- An inline diagnostic expectation appears in `const int (*x3(int x[3][3]))[3] { return x; } /* { dg-error "pointers to arrays with different qualifiers" } */`.
- An inline diagnostic expectation appears in `tvoid(z0); /* { dg-error "passing argument 1 of 'tvoid' discards 'const' qualifier from pointer target type" } */`.
- An inline diagnostic expectation appears in `tvoid(z1); /* { dg-warning "passing argument 1 of 'tvoid' discards 'const' qualifier from pointer target type" } */`.
