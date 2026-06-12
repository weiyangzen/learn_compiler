# Research: sources/gcc/gcc/testsuite/gcc.dg/fnegate-1.c

## Purpose
Runtime test that several syntactic forms of floating negation preserve values, including signed zero, under fast-math.

## Important APIs/Data Structures
- Top-level functions: dneg, dmult, ddiv, fneg, fmult, fdiv, ftest, dtest, main

## Control Flow
A small runtime `main` executes hand-picked cases, calling `abort` on any mismatch. Passing execution demonstrates that compile-time folding preserved observable semantics.

## Dependencies
- Primary dependency is the GCC front end and middle-end behavior selected by the embedded DejaGnu directives.

## Integration Points
- Integrates with the runtime branch of the GCC testsuite: the executable must be built and run successfully under DejaGnu.

## Risks
- Floating edge cases around signed zero, rounding mode assumptions, and NaN handling make the test sensitive to non-IEEE behavior or aggressive math flags.

## Test/Build Signals
- Mode: /* { dg-do run } */
- Options/feature gates: /* { dg-options "-O2 -ffast-math" } */
