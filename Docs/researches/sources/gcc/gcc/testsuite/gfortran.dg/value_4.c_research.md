# Research: sources/gcc/gcc/testsuite/gfortran.dg/value_4.c

## Purpose
Passing from fortran to C by value, using VALUE. This is identical to c_by_val_1.c, which performs the same function for %VAL. Contributed by Paul Thomas <pault@gcc.gnu.org>

## Important APIs/Data Structures
Defined functions: f_to_f__, i_to_i__, c_to_c__. Declared entry points: abort. Macros/constants: complex, _Complex_I.

## Control Flow
The translation unit is helper-oriented: f_to_f__, i_to_i__, c_to_c__ each perform one narrow operation and are invoked by external Fortran or Modula-2 drivers.

## Dependencies
The source depends on DejaGnu directives and on a paired Fortran testcase for the full scenario. Testsuite mode inferred from path: `compile`.

## Integration Points
Integration happens through the GCC testsuite harness: the file is compiled beside a Fortran peer, linked into one test executable or compile-only unit, and validated through dg directives, runtime exits, or diagnostic scans.

## Risks
Coverage is intentionally narrow and usually targets one regression or ABI edge, so unrelated frontend/runtime breakage can still go undetected.

## Test/Build Signals
Testsuite mode inferred from path: `compile`. Validation comes from compilation success, runtime exit status, or explicit scan directives in the surrounding testsuite entry.
