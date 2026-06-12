# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp20.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are f and g, and the harness uses `-O1` plus `-fdump-tree-vrp1` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: f and g.

## Control Flow
- The executable kernel uses conditional branches, conditional expressions, and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `f` returns a value derived from the optimized path.
- `g` returns a value derived from the optimized path.

## Dependencies
- External linkage points declared in the file include extern void abort () and extern void exit (int).
- Some upstream optimization stages are intentionally disabled via -fdisable-tree-ethread, -fdisable-tree-evrp, and -fdisable-tree-thread1 so the targeted pass is observed in isolation.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -fwrapv -O1 -fno-tree-fre -fdisable-tree-evrp -ftree-vrp -fdump-tree-vrp1 -fdisable-tree-ethread -fdisable-tree-thread1.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Folding predicate a_\.\* == 0 to 0" "vrp1" } } */ and /* { dg-final { scan-tree-dump "Folding predicate b_\.\* != 0 to 1" "vrp1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O1.
- Tree dump / statistics outputs requested: -fdump-tree-vrp1.
- Explicitly disabled passes: -fdisable-tree-ethread, -fdisable-tree-evrp, and -fdisable-tree-thread1.
- Key final assertions: { dg-final { scan-tree-dump "Folding predicate a_\.\* == 0 to 0" "vrp1" } } and { dg-final { scan-tree-dump "Folding predicate b_\.\* != 0 to 1" "vrp1" } }.
