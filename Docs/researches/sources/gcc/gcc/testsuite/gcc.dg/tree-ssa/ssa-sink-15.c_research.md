# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-sink-15.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets statement sinking into profitable branches or blocks. The main exercised entry points are f, and the harness uses `-O2` plus `-fdump-tree-optimized` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR79725 Verify we end up with a single BB and no loop.

## Important APIs/Data Structures
- Function definitions: f.

## Control Flow
- The executable kernel uses `for` loops to create the SSA shapes that the target pass should rewrite or preserve.
- `f` returns a value derived from the optimized path and iterates to expose loop transformations.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile { target size32plus `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-optimized.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "goto" 0 "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Target-specific gating means behavior may intentionally differ across architectures or ABI configurations.

## Test/Build Signals
- `dg-do`: compile { target size32plus .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump-times "goto" 0 "optimized" } }.
