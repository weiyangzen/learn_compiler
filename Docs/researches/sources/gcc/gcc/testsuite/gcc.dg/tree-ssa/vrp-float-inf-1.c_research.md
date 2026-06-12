# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp-float-inf-1.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are funky, and the harness uses `-O2` plus `-fdump-tree-evrp-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: funky.
- Compiler/runtime built-ins referenced: __builtin_inf.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_inf, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-evrp-details.
- Pass/fold success is observed through final dump scans, especially // { dg-final { scan-tree-dump-not " Inf,  Inf" "evrp" } }.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-evrp-details.
- Key final assertions: { dg-final { scan-tree-dump-not " Inf,  Inf" "evrp" } }.
