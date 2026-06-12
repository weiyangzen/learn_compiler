# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-pre-20.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets partial redundancy elimination and code hoisting. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-pre-stats` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We should have inserted two PHI nodes and the one in the i-loop should have 0.0 in the argument coming from the bb18 block.

## Important APIs/Data Structures
- Function definitions: foo.

## Control Flow
- The executable kernel uses `while` loops and explicit gotos to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` iterates to expose loop transformations.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-pre-stats -fno-tree-loop-im.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "New PHIs: 2" "pre" } } */ and /* { dg-final { scan-tree-dump "PHI <.*0\\\.0" "pre" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-pre-stats.
- Key final assertions: { dg-final { scan-tree-dump "New PHIs: 2" "pre" } } and { dg-final { scan-tree-dump "PHI <.*0\\\.0" "pre" } }.
