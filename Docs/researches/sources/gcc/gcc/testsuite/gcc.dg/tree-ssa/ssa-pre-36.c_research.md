# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-pre-36.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets partial redundancy elimination and code hoisting. The main exercised entry points are min_element and min, and the harness uses `-O2` plus `-fdump-tree-pre-stats` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We want to hoist the *min dereference before the loop.

## Important APIs/Data Structures
- Function definitions: min_element and min.

## Control Flow
- The executable kernel uses conditional branches, `for` loops, and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `min_element` returns a value derived from the optimized path and iterates to expose loop transformations.
- `min` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-pre-stats.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "HOIST inserted: 1" "pre" } } */ and /* { dg-final { scan-tree-dump-times "= \\\*" 2 "pre" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-pre-stats.
- Key final assertions: { dg-final { scan-tree-dump "HOIST inserted: 1" "pre" } } and { dg-final { scan-tree-dump-times "= \\\*" 2 "pre" } }.
