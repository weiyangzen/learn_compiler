# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp-float-11.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are test, and the harness uses `-O2` plus `-fdump-tree-evrp` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: test.
- Compiler/runtime built-ins referenced: __builtin_isnan.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- External linkage points declared in the file include extern void link_error ().
- It depends on GCC-recognized built-ins such as __builtin_isnan, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fno-thread-jumps -fdump-tree-evrp.
- Pass/fold success is observed through final dump scans, especially // { dg-final { scan-tree-dump-times "fast_sqrt" 2 "evrp" } } and // { dg-final { scan-tree-dump-not "link_error" "evrp" } }.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-evrp.
- Key final assertions: { dg-final { scan-tree-dump-times "fast_sqrt" 2 "evrp" } } and { dg-final { scan-tree-dump-not "link_error" "evrp" } }.
