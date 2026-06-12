# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-parameter-6.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR c/97131 - ICE: Segmentation fault in warn_parm_ptrarray_mismatch
- It exercises front-end redeclaration checking for array/pointer parameter forms and verifies which mismatches should be diagnosed or suppressed.

## Important APIs/Data Structures
- Functions under test: ms.
- Data structures: struct bm.

## Control Flow
- Most of the file is declarative rather than executable: it builds pairs or sequences of redeclarations whose composite types should either match or provoke `-Warray-parameter` or `-Wvla-parameter`.
- Executable bodies such as ms exist only to force the compiler to materialize the chosen parameter type and, in some cases, trigger follow-on bounds diagnostics.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- The file sits at the boundary between C front-end type compatibility logic and later argument-bound consumers such as `-Warray-bounds` and `access` attribute reasoning.

## Risks
- Because many checks depend on canonicalized parameter types, small front-end formatting changes can alter note or warning text without changing semantic behavior.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Wall.
- Diagnostic expectations present: error=1.
