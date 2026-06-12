# Research: sources/gcc/gcc/testsuite/gfortran.dg/c_by_val.c

## Purpose
Passing from fortran to C by value, using %VAL. This file supports a gfortran `BIND(C)` or assumed-type/rank test by providing a C-side entry point, driver, or data contract that the Fortran test must satisfy.

## Important APIs/data structures
Primary entry points or helpers defined in the file are `f_to_f__`, `f_to_f8__`, `i_to_i__`, `i_to_i8__`, `c_to_c__`, `c_to_c8__`. Notable local macros/constants include `complex`, `_Complex_I`.

## Control flow
The file exposes `f_to_f__` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking. Assertions and abort-style guards are used as the terminal oracle, so any ABI, metadata, or value mismatch fails the test immediately instead of trying to recover.

## Dependencies
Header dependencies visible in the file are `inttypes.h`. External linkage points include `extern void f_to_f__ (float*, float, float*, float**)`, `extern void f_to_f8__ (double*, double, double*, double**)`, `extern void i_to_i__ (int*, int, int*, int**)`, `extern void i_to_i8__ (int64_t*, int64_t, int64_t*, int64_t**)`, `extern void c_to_c__ (complex float*, complex float, complex float*, complex float**)`, `extern void c_to_c8__ (complex double*, complex double, complex double*, complex double**)`, `extern void abort (void)`.

## Integration points
The source participates in the gfortran DejaGnu testsuite, where a Fortran companion or driver links this object and uses its exported procedures or globals as the interoperability boundary.

## Risks
The code assumes exact ABI and metadata behavior; there is no soft recovery path, so minor layout or calling-convention drift becomes an immediate hard failure. The file targets ABI edge cases such as vector registers, complex scalars, virtual dispatch, or template mangling, all of which are historically prone to backend- and platform-specific regressions.

## Test/build signals
Success is implicit: the file contributes no rich output and instead relies on the absence of `assert`/`abort` failures during the companion test run.
