# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-hoist-4.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets PRE-driven hoisting and common subexpression reuse. The main exercised entry points are NumSift, and the harness uses `-O2` plus `-fdump-tree-optimized` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: From PR21485. There should be only two loads left.  And the final value in the

## Important APIs/Data Structures
- Function definitions: NumSift.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `NumSift` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-optimized.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "= \\*" 2 "optimized" } } */, /* { dg-final { scan-tree-dump-times "MAX_EXPR" 1 "optimized" } } */, and /* { dg-final { scan-tree-dump-times "= PHI" 1 "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump-times "= \\*" 2 "optimized" } }, { dg-final { scan-tree-dump-times "MAX_EXPR" 1 "optimized" } }, and { dg-final { scan-tree-dump-times "= PHI" 1 "optimized" } }.
