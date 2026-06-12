# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/split-path-13.c

## Purpose
This file is a split-path control-flow optimization regression testcase under `gcc.dg/tree-ssa`, with `split-path-13.c` serving as the reduced input that fixes one optimizer behavior in place. It constructs branches that the split-path pass or later CFG cleanup should duplicate or simplify into better path-sensitive SSA. The leading comment references `PR tree-optimization/112402`, which ties the testcase to a specific historical bug report or regression family. DejaGnu executes it as compile. The inline option contract enables -O2 -fsplit-paths -fdump-tree-split-paths-details. Its success criteria are anchored to tree dumps such as split-paths, split-paths-details.

## Important APIs/data structures
- Callable surface: foo.

## Control flow
Execution-relevant entrypoints in the file are foo. Visible control constructs include 1 `if`, 1 `for`, 1 `return`. The code sets up a branch pattern where duplicating or splitting a path should expose a simpler SSA graph to later passes.

## Dependencies
Compiler flag dependencies: -O2 -fsplit-paths -fdump-tree-split-paths-details. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 1 time(s). Dump-stage integration points include split-paths, split-paths-details. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/split-path-13.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
CFG duplication and path-splitting heuristics can change across optimizer tuning, making exact dump expectations somewhat fragile.

## Test/build signals
Build/test signal summary: 26 source lines, 527 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), 1 function-like entrypoint(s), dump coverage for split-paths, split-paths-details, directive-driven tree-SSA regression coverage.
