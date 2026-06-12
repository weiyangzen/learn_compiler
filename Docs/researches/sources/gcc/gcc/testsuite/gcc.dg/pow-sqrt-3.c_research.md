# Research: sources/gcc/gcc/testsuite/gcc.dg/pow-sqrt-3.c

## Purpose
- This file is a wrapper test for GCC's `pow`/`sqrt` simplification logic under aggressive math optimization. Its purpose is to set options and macro parameters, then delegate the actual runtime or compile-time checks to the shared included test body.

## Important APIs/Data Structures
- The `pow`/`sqrt` simplification family is driven by test parameters and a shared include file, with this wrapper file selecting optimization depth and exponent constants.
- Preprocessor macros such as `EXPN` are part of the data contract passed into the shared test body.

## Control Flow
- Control enters through the shared included test body rather than this wrapper file's own functions.
- This wrapper configures the math optimization environment first, then relies on the included code to execute the actual runtime assertions or folding checks.

## Dependencies
- Direct textual dependencies are limited to `pow-sqrt.x`. Those includes are part of the test contract, but this report does not inspect any unlisted include bodies.
- Execution also depends on the named DejaGnu effective-target capability, which decides whether the harness even schedules the test.

## Integration Points
- The file integrates with the testsuite harness through its DejaGnu directives and, where present, dump scans or runtime assertions that validate a specific compiler stage.

## Risks
- Fast-math simplification tests depend on target floating-point properties and optimization heuristics, so changes in folding depth or math-mode handling can affect them even without user-visible regressions elsewhere.
- Included helper bodies outside the listed source set are uninspected here, so any subtle behavior delegated into them is a residual uncertainty in this report.

## Test/Build Signals
- Compilation mode is declared inline via `/* { dg-do run } */`.
- Driver options are part of the test contract via `/* { dg-options "-O2 -ffast-math --param max-pow-sqrt-depth=3" } */`.
- Execution is gated on a DejaGnu target capability via `/* { dg-require-effective-target double64plus } */`.
