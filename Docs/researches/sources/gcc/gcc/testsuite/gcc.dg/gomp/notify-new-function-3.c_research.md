# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/notify-new-function-3.c

## Purpose
This file validates OpenMP lowering for `notify new function 3` by compiling with dump options and scanning GCC output. The source is intentionally small, but its clause mix and loop shape are arranged to force a stable set of `GOMP` builtins or optimized dump markers.

## Important APIs/Data Structures
- Testsuite contract: `dg-do` appears 1 time(s): dg-do compile. `dg-options` appears 1 time(s): dg-options "-O2 -ftree-parallelize-loops=2 -fdump-tree-ompexpssa". `dg-final` appears 1 time(s): dg-final { scan-tree-dump-times "Added new ssa gimple function foo\\.\[\\\$_\]loopfn\\.0 to callgraph" 1 "ompexpssa2".
- Defined functions: `foo`. These bodies carry loop nests, clause combinations, or result checks into GCC analysis.

## Control Flow
1. `foo` is a carrier for 1 `for` loop(s).

## Dependencies
- The file depends on GCC OpenMP support because the interesting parse, semantic, and lowering paths are only activated by the `gcc.dg/gomp` harness and its OpenMP flags.
- Most dependencies are implicit compiler facilities rather than linked libraries; many of these tests avoid headers to keep IR and affine structure stable across targets.

## Integration Points
- The source integrates with DejaGnu through inline `dg-*` annotations, so statement ordering and line placement are part of the contract.

## Risks
- These tests are sensitive to diagnostic wording, source locations, and structured-block boundaries. Legitimate front-end refactors can fail them if messages move or are rephrased without coordinated updates.
- Clause legality in OpenMP often depends on exact loop-form invariants, declaration timing, and nesting rules, so seemingly harmless AST normalization changes can create false regressions or miss real ones.
- Dump-scan variants are brittle against optimizer renaming or equivalent lowering changes because they assert on textual IR markers rather than on semantic equivalence.

## Test/Build Signals
- Execution mode is declared inline: dg-do compile.
- Compiler flag signal: dg-options "-O2 -ftree-parallelize-loops=2 -fdump-tree-ompexpssa".
- Post-compilation validation uses 1 `dg-final` check(s), usually `scan-tree-dump` assertions over optimized, OpenMP, or `graphite` dump streams.
