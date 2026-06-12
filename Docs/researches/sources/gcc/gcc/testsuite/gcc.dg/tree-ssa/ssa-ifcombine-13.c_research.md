# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-ifcombine-13.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets if-combine canonicalization and condition merging. The main exercised entry points are f1, and the harness uses `-O1` plus `-fdump-tree-optimized-details-blocks` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Disable phi-opt as it is no longer confused by predicate which had allowed ifcombine to work in the past. Note this testcase is about ifcombine rather than phi-opt.

## Important APIs/Data Structures
- Function definitions: f1.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `f1` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O1 -fdump-tree-optimized-details-blocks --param logical-op-non-short-circuit=1 -fno-ssa-phiopt.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-not "if" "optimized" } } */ and /* { dg-final { scan-tree-dump-not "Invalid sum" "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O1.
- Tree dump / statistics outputs requested: -fdump-tree-optimized-details-blocks.
- Key final assertions: { dg-final { scan-tree-dump-not "if" "optimized" } } and { dg-final { scan-tree-dump-not "Invalid sum" "optimized" } }.
