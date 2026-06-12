# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cmpbit-1.c

## Purpose
Combines related comparison booleans and expects the optimizer to remove raw bitwise `and` and `or` nodes even without reassociation. The file header frames it as: We should be able to optimize these without reassociation too.

## Important APIs/data structures
Local entry points are f, f1, g, g1.

## Control flow
Each helper computes two related boolean comparisons and merges them with `&` or `|`. The important behavior is that the optimizer recognizes implication between the comparisons and keeps only the stronger relation. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 4 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O1 -fno-tree-reassoc -fdump-tree-optimized-raw

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "bit_and_expr," "optimized", scan-tree-dump-not "bit_ior_expr," "optimized", scan-tree-dump-times "gt_expr," 1 "optimized", scan-tree-dump-times "ge_expr," 1 "optimized", and 2 more

## Risks
These checks catch overly local boolean simplification: if GCC fails to see that one comparison implies another, redundant bitwise boolean operations remain in optimized trees.

## Test/build signals
Modes: compile. Options: -O1 -fno-tree-reassoc -fdump-tree-optimized-raw. Dump checks: scan-tree-dump-not "bit_and_expr," "optimized", scan-tree-dump-not "bit_ior_expr," "optimized", scan-tree-dump-times "gt_expr," 1 "optimized", scan-tree-dump-times "ge_expr," 1 "optimized", and 2 more.
