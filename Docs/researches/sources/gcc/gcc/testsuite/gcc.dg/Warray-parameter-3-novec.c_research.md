# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-parameter-3-novec.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR c/50584 - No warning for passing small array to C99 static array declarator
- It exercises front-end redeclaration checking for array/pointer parameter forms and verifies which mismatches should be diagnosed or suppressed.

## Important APIs/Data Structures
- Functions under test: __attribute__.
- Pragmas: GCC optimize ("2,no-tree-vectorize").
- Attributes in play: noipa.

## Control Flow
- Most of the file is declarative rather than executable: it builds pairs or sequences of redeclarations whose composite types should either match or provoke `-Warray-parameter` or `-Wvla-parameter`.
- Executable bodies such as __attribute__ exist only to force the compiler to materialize the chosen parameter type and, in some cases, trigger follow-on bounds diagnostics.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- The file sits at the boundary between C front-end type compatibility logic and later argument-bound consumers such as `-Warray-bounds` and `access` attribute reasoning.

## Risks
- Analyzer precision may differ when vectorization is enabled, which is why some variants pin `-fno-tree-vectorize`.
- Because many checks depend on canonicalized parameter types, small front-end formatting changes can alter note or warning text without changing semantic behavior.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Wall -Warray-parameter=1.
- Diagnostic expectations present: warning=1.
