# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cast-3.c

## Purpose
Collapses equivalent cast-and-compare chains to the constant result `1`. The file header frames it as: PR tree-optimization/117776

## Important APIs/data structures
Local entry points are f, g.

## Control flow
Control flow is minimal; the proof lives in a short conversion chain whose optimized dump should either remove an intermediate cast type entirely or fold the whole expression to a constant. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 2 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-times "return 1" 2 "optimized"

## Risks
The main risk is keeping redundant type churn in optimized GIMPLE or, worse, folding through conversions incorrectly and changing signedness-sensitive behavior.

## Test/build signals
Modes: compile. Options: -O2 -fdump-tree-optimized. Dump checks: scan-tree-dump-times "return 1" 2 "optimized".
