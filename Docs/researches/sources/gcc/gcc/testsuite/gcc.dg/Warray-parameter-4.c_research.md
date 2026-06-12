# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-parameter-4.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR c/50584 - No warning for passing small array to C99 static array declarator Verify warnings for multidimensional arrays, including mismatches in bounds of arrays of VLAs. (Mismatches in variable bounds are diagnosed by -Wvla-parameter.)
- It exercises front-end redeclaration checking for array/pointer parameter forms and verifies which mismatches should be diagnosed or suppressed.

## Important APIs/Data Structures
- The file is intentionally small and uses only ordinary function declarations plus `dg-*` directives as the effective API surface.

## Control Flow
- Most of the file is declarative rather than executable: it builds pairs or sequences of redeclarations whose composite types should either match or provoke `-Warray-parameter` or `-Wvla-parameter`.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: int n1, n2.
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- The file sits at the boundary between C front-end type compatibility logic and later argument-bound consumers such as `-Warray-bounds` and `access` attribute reasoning.

## Risks
- Because many checks depend on canonicalized parameter types, small front-end formatting changes can alter note or warning text without changing semantic behavior.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Wall -Warray-parameter=2.
- Diagnostic expectations present: warning=21, message=6.
