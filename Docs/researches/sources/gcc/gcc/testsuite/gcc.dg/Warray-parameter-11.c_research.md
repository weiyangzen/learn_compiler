# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-parameter-11.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR c/101702 - ICE on invalid function redeclaration
- It exercises front-end redeclaration checking for array/pointer parameter forms and verifies which mismatches should be diagnosed or suppressed.

## Important APIs/Data Structures
- Data structures: struct S.
- Macros driving the scenario: copysign.
- Builtins referenced directly: __builtin_copysign.

## Control Flow
- Most of the file is declarative rather than executable: it builds pairs or sequences of redeclarations whose composite types should either match or provoke `-Warray-parameter` or `-Wvla-parameter`.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: struct S *sp.
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- The file sits at the boundary between C front-end type compatibility logic and later argument-bound consumers such as `-Warray-bounds` and `access` attribute reasoning.

## Risks
- Because many checks depend on canonicalized parameter types, small front-end formatting changes can alter note or warning text without changing semantic behavior.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Wall.
- Diagnostic expectations present: warning=2.
