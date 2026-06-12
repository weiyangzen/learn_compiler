# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp-float-relations-1.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are foo1 and foo2, and the harness uses `-O2` plus `-fdump-tree-evrp` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: This conditional should be folded away.

## Important APIs/Data Structures
- Function definitions: foo1 and foo2.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- Some upstream optimization stages are intentionally disabled via -fdisable-tree-fre1 so the targeted pass is observed in isolation.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdisable-tree-fre1 -fdump-tree-evrp.
- Pass/fold success is observed through final dump scans, especially // { dg-final { scan-tree-dump-not "link_error" "evrp" } } and // { dg-final { scan-tree-dump-times "if \\(a_2\\(D\\) != b_3\\(D\\)" 1 "evrp" } }.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-evrp.
- Explicitly disabled passes: -fdisable-tree-fre1.
- Key final assertions: { dg-final { scan-tree-dump-not "link_error" "evrp" } } and { dg-final { scan-tree-dump-times "if \\(a_2\\(D\\) != b_3\\(D\\)" 1 "evrp" } }.
