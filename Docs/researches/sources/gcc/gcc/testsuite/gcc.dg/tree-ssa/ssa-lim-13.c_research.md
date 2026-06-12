# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-lim-13.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets loop invariant motion and store/load motion. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-lim2-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: foo.

## Control Flow
- Control flow is written directly in GIMPLE basic-block form, so the test encodes CFG edges, PHI merges, and threading opportunities explicitly instead of relying on front-end lowering.
- `foo` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fgimple -fdump-tree-lim2-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Moving statement" 2 "lim2" } } */ and /* { dg-final { scan-tree-dump "ABSU_EXPR" "lim2" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-lim2-details.
- Key final assertions: { dg-final { scan-tree-dump-times "Moving statement" 2 "lim2" } } and { dg-final { scan-tree-dump "ABSU_EXPR" "lim2" } }.
