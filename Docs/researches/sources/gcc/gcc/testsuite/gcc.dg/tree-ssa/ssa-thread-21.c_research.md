# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-thread-21.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets jump threading across SSA CFG edges. The main exercised entry points are main, and the harness uses `-O2` plus `-fdump-tree-optimized and -fdump-tree-thread2-stats` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Disable phiopt as the threading opportunity  goes away. We need to perform a non-multi-way branch FSM thread creating an

## Important APIs/Data Structures
- Function definitions: main.

## Control Flow
- The executable kernel uses conditional branches and `for` loops to create the SSA shapes that the target pass should rewrite or preserve.
- `main` iterates to expose loop transformations.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-thread2-stats -fdump-tree-optimized -fno-ssa-phiopt.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Jumps threaded: 1" "thread2" } } */ and /* { dg-final { scan-tree-dump-not "foo" "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized and -fdump-tree-thread2-stats.
- Key final assertions: { dg-final { scan-tree-dump "Jumps threaded: 1" "thread2" } } and { dg-final { scan-tree-dump-not "foo" "optimized" } }.
