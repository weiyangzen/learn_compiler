# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cmp-2.c

## Purpose
Checks forward propagation of `(a == 115) - 1` into an inequality form. The file header frames it as: PR tree-optimization/110949

## Important APIs/data structures
Local entry points are f1.

## Control flow
These are short algebraic simplification tests: one or two expressions are lowered to GIMPLE, then later passes are expected to replace them with simpler comparison logic. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O1 -fdump-tree-forwprop

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump " != 115" "forwprop1", scan-tree-dump-not " == 115" "forwprop1"

## Risks
The regression risk is algebraic simplification that misses an obvious canonical form or rewrites a comparison in a way that depends on integer width unexpectedly.

## Test/build signals
Modes: compile. Options: -O1 -fdump-tree-forwprop. Dump checks: scan-tree-dump " != 115" "forwprop1", scan-tree-dump-not " == 115" "forwprop1".
