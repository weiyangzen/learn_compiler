# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cmp-1.c

## Purpose
Exercises comparison simplification around `INT_MIN` masking and removal of an intermediate `ABS_EXPR` after optimization. The file header frames it as: This should work even if int is not 32 bits, it is just not meaningful in that case.

## Important APIs/data structures
Local entry points are f, g.

## Control flow
These are short algebraic simplification tests: one or two expressions are lowered to GIMPLE, then later passes are expected to replace them with simpler comparison logic. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 2 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O -fdump-tree-gimple -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "-2147483648" "optimized", scan-tree-dump " < 0" "optimized", scan-tree-dump "ABS_EXPR" "gimple", scan-tree-dump-not "ABS_EXPR" "optimized"

## Risks
The regression risk is algebraic simplification that misses an obvious canonical form or rewrites a comparison in a way that depends on integer width unexpectedly.

## Test/build signals
Modes: compile. Options: -O -fdump-tree-gimple -fdump-tree-optimized. Dump checks: scan-tree-dump-not "-2147483648" "optimized", scan-tree-dump " < 0" "optimized", scan-tree-dump "ABS_EXPR" "gimple", scan-tree-dump-not "ABS_EXPR" "optimized".
