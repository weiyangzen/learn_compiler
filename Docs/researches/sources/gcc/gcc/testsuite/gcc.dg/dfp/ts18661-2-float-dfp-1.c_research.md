# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/ts18661-2-float-dfp-1.c

## Purpose
Test DFP macros defined in <float.h> with DFP support.  TS 18661-2

## Important APIs/Data Structures
- Macros: __STDC_WANT_IEC_60559_DFP_EXT__

## Control Flow
The file sets the relevant feature-test macro and then `#include`s `c23-float-dfp-1.c`, reusing its preprocessor assertions under a different standards gate.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -std=gnu99.
- Includes: c23-float-dfp-1.c.

## Integration Points
- Consumes in-manifest helper/source fixtures: c23-float-dfp-1.c.
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- These cases depend on exception flags or rounding state, so a backend that computes the right numeric result while mishandling fenv state will still be caught.
- Target support for decimal fenv hooks is a hard prerequisite; missing hooks change coverage into a skip.

## Test/Build Signals
- Harness action: compile }.
- Active options: -std=gnu99.
