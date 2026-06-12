# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cfgcleanup-1.c

## Purpose
Checks that DCE and CFG cleanup erase a dead nested `if` structure entirely. The file header frames it as: Dce should get rid of the initializers and cfgcleanup should elliminate ifs

## Important APIs/data structures
Local entry points are cleanup.

## Control flow
The single function creates a deliberately redundant nested conditional graph. The test passes if dead-code elimination and CFG cleanup erase all surviving `if` statements from the selected dump. Observed control-flow markers in the source: 3 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -fdump-tree-dce2

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-times "if " 0 "dce2"

## Risks
This is a pure control-flow simplification check, so the risk is stale branches surviving past DCE or cfgcleanup removing the wrong edge when nested conditions collapse.

## Test/build signals
Modes: compile. Options: -O2 -fdump-tree-dce2. Dump checks: scan-tree-dump-times "if " 0 "dce2".
