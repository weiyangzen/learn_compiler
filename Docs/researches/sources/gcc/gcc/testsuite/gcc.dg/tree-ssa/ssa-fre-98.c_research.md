# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-98.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-fre1-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We want the redundant PHI for j to disappear.

## Important APIs/Data Structures
- Function definitions: foo.

## Control Flow
- The executable kernel uses `while` loops to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path and iterates to expose loop transformations.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-fre1-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Replaced redundant PHI node defining j" "fre1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-fre1-details.
- Key final assertions: { dg-final { scan-tree-dump "Replaced redundant PHI node defining j" "fre1" } }.
