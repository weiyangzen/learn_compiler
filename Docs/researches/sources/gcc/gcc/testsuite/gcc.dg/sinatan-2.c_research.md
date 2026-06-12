# Research: sources/gcc/gcc/testsuite/gcc.dg/sinatan-2.c

## Purpose
There must be no calls to sin, cos, or atan. Verifies Ofast simplifications for sin(atan(x)) and cos(atan(x)) across floating-point modes near overflow-sensitive boundaries.

## Important APIs/Data Structures
Defined functions: sinatan_, cosatan_, sinatanf_, cosatanf_, sinatanl_, cosatanl_.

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
