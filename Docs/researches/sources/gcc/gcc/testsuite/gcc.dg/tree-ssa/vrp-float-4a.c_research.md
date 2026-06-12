# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp-float-4a.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-evrp` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: The false side of x == x implies NAN, so we should be able to fold this.

## Important APIs/Data Structures
- Function definitions: foo.
- Compiler/runtime built-ins referenced: __builtin_isnan.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_isnan, which are part of the optimization contract under test.
- Some upstream optimization stages are intentionally disabled via -fdisable-tree-fre1 so the targeted pass is observed in isolation.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fno-thread-jumps -fdisable-tree-fre1 -fdump-tree-evrp.
- Pass/fold success is observed through final dump scans, especially // { dg-final { scan-tree-dump-not "link_error" "evrp" } }.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-evrp.
- Explicitly disabled passes: -fdisable-tree-fre1.
- Key final assertions: { dg-final { scan-tree-dump-not "link_error" "evrp" } }.
