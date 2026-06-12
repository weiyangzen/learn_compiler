# Research: sources/gcc/gcc/testsuite/gfortran.dg/use_only_3.inc

## Purpose
Supplies shared Fortran test content for `use_only_3.inc` so multiple gfortran drivers can exercise one parsing or runtime corner case without duplicating code.

## Important APIs/Data Structures
Fortran modules/interfaces: kinds, constants, parameters, control_flags, gvecw, plus, gvecs, electrons_base, and 4 more. Contained procedures: in, randomization, fix_dependencies, check_flags, cut, around, for, deallocate_gvecw, and 56 more. The include also carries parameterized constants and test data definitions used by the enclosing source.

## Control Flow
The shared Fortran snippet includes executable loops and I/O paths (12 `DO` occurrences visible here), so enclosing tests inherit both declarations and the main numeric/parsing exercise.

## Dependencies
The include depends on the enclosing Fortran compilation unit and the gfortran testsuite directives that select it. Testsuite mode inferred from path: `compile`.

## Integration Points
Integration happens through the GCC testsuite harness: the file is compiled beside a Fortran peer, linked into one test executable or compile-only unit, and validated through dg directives, runtime exits, or diagnostic scans.

## Risks
Coverage is intentionally narrow and usually targets one regression or ABI edge, so unrelated frontend/runtime breakage can still go undetected. Shared include snippets can hide duplication of assumptions across multiple tests when one snippet changes.

## Test/Build Signals
Testsuite mode inferred from path: `compile`. Validation comes from compilation success, runtime exit status, or explicit scan directives in the surrounding testsuite entry.
