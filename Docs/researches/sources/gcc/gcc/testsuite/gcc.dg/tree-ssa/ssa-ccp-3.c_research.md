# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-ccp-3.c

## Purpose
This file is an SSA CCP regression testcase under `gcc.dg/tree-ssa`, with `ssa-ccp-3.c` serving as the reduced input that fixes one optimizer behavior in place. It exercises constant propagation on SSA names, including path-sensitive constants, folded branches, and value-range-driven rewrites. DejaGnu executes it as compile. The inline option contract enables -O -fdump-tree-ccp2. Its success criteria are anchored to tree dumps such as ccp2.

## Important APIs/data structures
- Callable surface: link_error, test6, alloc, test66, test666.
- File-scope objects or declaration anchors: g2, gca1, rgc1, gci1, rgi1.
- Attribute spellings: malloc.
- The important data is the branch predicate and any PHI-like value merge encoded by the reduced control-flow graph.

## Control flow
Execution-relevant entrypoints in the file are link_error, test6, alloc, test66, test666. Visible control constructs include 32 `if`.

## Dependencies
Attribute syntax dependencies: malloc. Compiler flag dependencies: -O -fdump-tree-ccp2. It primarily depends on GCC middle-end behavior plus the DejaGnu tree-dump scanning framework.

## Integration points
`dg-final` appears 1 time(s). Dump-stage integration points include ccp2. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-ccp-3.c` participates as a standard `gcc.dg/tree-ssa` testcase whose pass-specific success is determined by dump scans, compile outcome, or runtime checks.

## Risks
The main risk is middle-end refactoring or dump-format churn that changes the observable optimization signature this testcase scans for.

## Test/build signals
Build/test signal summary: 136 source lines, 2382 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), 5 function-like entrypoint(s), dump coverage for ccp2, attribute coverage, directive-driven tree-SSA regression coverage.
