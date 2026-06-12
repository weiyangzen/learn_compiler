# Research: sources/gcc/gcc/testsuite/gcc.dg/pointer-array-atomic.c

## Purpose
- This file checks how GCC handles pointer and array compatibility when `_Atomic` element qualification is involved. Its purpose is to cover call, return, initialization, assignment, arithmetic, comparison, and conditional contexts in one compact compile-only test.

## Important APIs/Data Structures
- The important types are pointer and array forms of `_Atomic` element types, which GCC must treat as distinct from non-atomic equivalents.
- Function parameters, return types, assignments, comparisons, and conditional expressions are all exercised to confirm where conversions are incompatible.

## Control Flow
- The body walks through representative contexts in a fixed order: function calls, return paths, initialization, assignment, pointer subtraction, comparisons, and conditional expressions.
- No runtime result matters; the compiler's type-checking at each statement is the actual control-flow milestone for the test harness.

## Dependencies
- The file is mostly self-contained and relies on GCC builtins, standard syntax, or forward declarations rather than large local includes.
- Several behaviors also rely on GCC-specific language extensions or builtins present in the source itself.

## Integration Points
- The main integration point is GCC front-end semantic analysis: the test feeds a source pattern to the parser/type checker and expects the listed diagnostics.

## Risks
- The risk area is qualifier propagation across array decay and pointer conversions; a small type-system change can alter many warning sites at once.

## Test/Build Signals
- Compilation mode is declared inline via `/* { dg-do compile } */`.
- Driver options are part of the test contract via `/* { dg-options "-fpermissive -std=c11" } */`.
- An inline diagnostic expectation appears in `int (*x2(_Atomic int x[3][3]))[3] { return x; } /* { dg-warning "returning '_Atomic int \\(\\*\\)\\\[3\\\]' from a function with incompatible return type" } */`.
- An inline diagnostic expectation appears in `_Atomic int (*x3(int x[3][3]))[3] { return x; } /* { dg-warning "returning 'int \\(\\*\\)\\\[3\\\]' from a function with incompatible return type" } */`.
- An inline diagnostic expectation appears in `transpose0(y0, x0); /* { dg-warning "passing argument 2 of 'transpose0' from incompatible pointer type" } */`.
- An inline diagnostic expectation appears in `transpose1(y1, o1); /* { dg-warning "passing argument 2 of 'transpose1' from incompatible pointer type" } */`.
