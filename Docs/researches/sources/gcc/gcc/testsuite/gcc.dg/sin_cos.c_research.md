# Research: sources/gcc/gcc/testsuite/gcc.dg/sin_cos.c

## Purpose
This maps to essentially the same gimple that is generated for gnat.dg/sin_cos.adb, on platforms that use the wraplf variant of Ada.Numerics.Aux_Float.  The value of EPSILON is not relevant to the test, but the test must be there to keep the conversions in different BBs long enough to trigger the problem that prevented the sincos optimization, because the arguments passed to sin and cos didn't get unified into a single SSA_NAME in time for sincos. Checks optimized handling of paired trigonometric computations.

## Important APIs/Data Structures
Defined functions: my_sinf, wrap_sinf, my_cosf, wrap_cosf, my_sin_cos. Headers pulled in: math.h.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes 2 conditional checks.

## Dependencies
Direct textual dependencies are math.h.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2`.
