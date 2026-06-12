# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-parameter.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR c/50584 - No warning for passing small array to C99 static array declarator Verify that -Warray-parameter diagnoses mismatches in array (and pointer) arrguments between redeclarations of the same function. Also verify that the array/pointer argument form in a mismatched redeclaration doesn't override the form in the initial declaration.
- It exercises front-end redeclaration checking for array/pointer parameter forms and verifies which mismatches should be diagnosed or suppressed.

## Important APIs/Data Structures
- Functions under test: f1ia_, f1ia_p, f1p_ia, f1ias2, f1ia1_x, f1ias2_s3.
- Macros driving the scenario: ALIGN.
- Attributes in play: aligned (__alignof__ (char[N], unused.

## Control Flow
- Most of the file is declarative rather than executable: it builds pairs or sequences of redeclarations whose composite types should either match or provoke `-Warray-parameter` or `-Wvla-parameter`.
- Executable bodies such as f1ia_, f1ia_p, f1p_ia, f1ias2, f1ia1_x, f1ias2_s3 exist only to force the compiler to materialize the chosen parameter type and, in some cases, trigger follow-on bounds diagnostics.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- The file sits at the boundary between C front-end type compatibility logic and later argument-bound consumers such as `-Warray-bounds` and `access` attribute reasoning.

## Risks
- Because many checks depend on canonicalized parameter types, small front-end formatting changes can alter note or warning text without changing semantic behavior.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Wall -Warray-parameter -Wno-vla-parameter.
- Diagnostic expectations present: warning=26, message=21.
