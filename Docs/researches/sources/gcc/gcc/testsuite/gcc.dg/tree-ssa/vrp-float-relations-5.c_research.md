# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp-float-relations-5.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are foo1 and foo2, and the harness uses `-O2` plus `-fdump-tree-evrp` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Relation at this point is VREL_GT.

## Important APIs/Data Structures
- Function definitions: foo1 and foo2.

## Control Flow
- Control flow is written directly in GIMPLE basic-block form, so the test encodes CFG edges, PHI merges, and threading opportunities explicitly instead of relying on front-end lowering.
- `foo1` returns a value derived from the optimized path.
- `foo2` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fgimple -fdump-tree-evrp.
- Pass/fold success is observed through final dump scans, especially // { dg-final { scan-tree-dump-not "link_error" "evrp" } }.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-evrp.
- Key final assertions: { dg-final { scan-tree-dump-not "link_error" "evrp" } }.
