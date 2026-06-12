# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/split-path-1.c

## Purpose
This file is a split-path control-flow optimization regression testcase under `gcc.dg/tree-ssa`, with `split-path-1.c` serving as the reduced input that fixes one optimizer behavior in place. It constructs branches that the split-path pass or later CFG cleanup should duplicate or simplify into better path-sensitive SSA. DejaGnu executes it as run. The inline option contract enables -O2 -fsplit-paths -fdump-tree-split-paths-details --param max-jump-thread-duplication-stmts=20 -fno-ssa-phiopt -fno-tree-loop-if-convert. Its success criteria are anchored to tree dumps such as split-paths, split-paths-details.

## Important APIs/data structures
- Callable surface: test, malloc, main, abort.
- Preprocessor macros: RGBMAX.

## Control flow
Execution-relevant entrypoints in the file are test, malloc, main, abort. Visible control constructs include 2 `if`, 2 `for`, 2 `return`. The code sets up a branch pattern where duplicating or splitting a path should expose a simpler SSA graph to later passes.

## Dependencies
Direct includes: <stdio.h>, <stdlib.h>, <ctype.h>. Compiler flag dependencies: -O2 -fsplit-paths -fdump-tree-split-paths-details --param max-jump-thread-duplication-stmts=20 -fno-ssa-phiopt -fno-tree-loop-if-convert. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 1 time(s). Dump-stage integration points include split-paths, split-paths-details. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/split-path-1.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
CFG duplication and path-splitting heuristics can change across optimizer tuning, making exact dump expectations somewhat fragile.

## Test/build signals
Build/test signal summary: 70 source lines, 1574 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), 3 direct include(s), 4 function-like entrypoint(s), 1 macro definition(s), dump coverage for split-paths, split-paths-details, directive-driven tree-SSA regression coverage.
