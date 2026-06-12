# Research: sources/gcc/gcc/testsuite/gcc.dg/sinhovercosh-1.c

## Purpose
There must be no calls to sinh, cosh, or atanh. Checks optimization of sinh/cosh ratio identities against expected runtime results.

## Important APIs/Data Structures
Defined functions: sinhovercosh_, sinhfovercoshf_, sinhlovercoshl_.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Target or harness constraints are encoded through directives such as /* { dg-require-effective-target c99_runtime } */.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `compile`. Key options: `-Ofast -fdump-tree-optimized`. Observed test signals include `scan-tree-dump`. Target-support filters or skip/xfail rules are active for this case.
