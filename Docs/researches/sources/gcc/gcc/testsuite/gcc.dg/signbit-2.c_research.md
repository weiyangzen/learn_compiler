# Research: sources/gcc/gcc/testsuite/gcc.dg/signbit-2.c

## Purpose
This test does not work when the truth type does not match vector type. Exercises sign-bit related folding and runtime semantics so optimized code agrees with conservative evaluation on edge cases.

## Important APIs/Data Structures
Defined functions: fun1, fun2. Headers pulled in: stdint.h.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes loop constructs (2 for).

## Dependencies
Direct textual dependencies are stdint.h. Target or harness constraints are encoded through directives such as /* { dg-skip-if "no fallback for MVE" { arm_mve } } */; /* { dg-final { scan-tree-dump {\s+>\s+\{ 0(, 0)+ \}} optimized { target vect_shift xfail amdgcn-*-* } } } */; /* { dg-final { scan-tree-dump-not {\s+>>\s+31} optimized { xfail amdgcn-*-* } } } */.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O3 -fdump-tree-optimized`. Observed test signals include `scan-tree-dump`. Target-support filters or skip/xfail rules are active for this case.
