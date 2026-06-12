# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-parameter-8.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- Verify that combinations of array type qualifiers render correctly.
- It exercises front-end redeclaration checking for array/pointer parameter forms and verifies which mismatches should be diagnosed or suppressed.

## Important APIs/Data Structures
- The file is intentionally small and uses only ordinary function declarations plus `dg-*` directives as the effective API surface.

## Control Flow
- Most of the file is declarative rather than executable: it builds pairs or sequences of redeclarations whose composite types should either match or provoke `-Warray-parameter` or `-Wvla-parameter`.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: int n; int n1, n2.
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- The file sits at the boundary between C front-end type compatibility logic and later argument-bound consumers such as `-Warray-bounds` and `access` attribute reasoning.

## Risks
- Because many checks depend on canonicalized parameter types, small front-end formatting changes can alter note or warning text without changing semantic behavior.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Warray-parameter.
- Diagnostic expectations present: warning=8, message=7.
