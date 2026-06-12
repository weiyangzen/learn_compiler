# Research: sources/gcc/gcc/testsuite/gcc.dg/signbit-sa.c

## Purpose
Some versions of Solaris <math.h> give strict-aliasing warnings for signbit. Exercises sign-bit related folding and runtime semantics so optimized code agrees with conservative evaluation on edge cases.

## Important APIs/Data Structures
Defined functions: main. Headers pulled in: math.h.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file.

## Dependencies
Direct textual dependencies are math.h. Target or harness constraints are encoded through directives such as /* { dg-require-effective-target c99_runtime } */.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `unspecified`. Key options: `-std=c99 -O2 -Wstrict-aliasing`. Target-support filters or skip/xfail rules are active for this case.
