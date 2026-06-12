# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp36.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-vrp1-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: foo.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path.

## Dependencies
- Some upstream optimization stages are intentionally disabled via -fdisable-tree-evrp so the targeted pass is observed in isolation.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdisable-tree-evrp -fdump-tree-vrp1-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Removing dead stmt:\[^\r\n\]* = i_.* == 1" "vrp1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-vrp1-details.
- Explicitly disabled passes: -fdisable-tree-evrp.
- Key final assertions: { dg-final { scan-tree-dump "Removing dead stmt:\[^\r\n\]* = i_.* == 1" "vrp1" } }.
