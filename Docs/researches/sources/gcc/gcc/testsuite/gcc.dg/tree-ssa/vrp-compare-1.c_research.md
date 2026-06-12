# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp-compare-1.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are f1, and the harness uses `-O2` plus `-fdump-tree-evrp-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR tree-optimization/28794 `x > 0` should be optimized to just `x != 0`

## Important APIs/Data Structures
- Function definitions: f1.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `f1` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-evrp-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Simplified relational" 1 "evrp" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-evrp-details.
- Key final assertions: { dg-final { scan-tree-dump-times "Simplified relational" 1 "evrp" } }.
