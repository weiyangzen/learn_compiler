# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-sink-4.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets statement sinking into profitable branches or blocks. The main exercised entry points are main, and the harness uses `-O2` plus `-fdump-tree-sink-stats` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We should sink the first a = b + c calculation into the else branch

## Important APIs/Data Structures
- Function definitions: main.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- External linkage points declared in the file include extern int foo (int *, int *) and extern int foo2 (int).

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-sink-stats.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Sunk statements: 1" 1 "sink1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-sink-stats.
- Key final assertions: { dg-final { scan-tree-dump-times "Sunk statements: 1" 1 "sink1" } }.
