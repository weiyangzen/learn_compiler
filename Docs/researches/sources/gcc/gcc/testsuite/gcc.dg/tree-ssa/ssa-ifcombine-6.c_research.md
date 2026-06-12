# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-ifcombine-6.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets if-combine canonicalization and condition merging. The main exercised entry points are foo1 and foo2, and the harness uses `default optimization` plus `-fdump-tree-ifcombine-details-blocks` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: The special treatment of a & 1 != 0 in fold caused the pattern not to be recognized due to extra conversions inserted.

## Important APIs/Data Structures
- Function definitions: foo1 and foo2.

## Control Flow
- The executable kernel uses conditional branches and explicit gotos to create the SSA shapes that the target pass should rewrite or preserve.
- `foo1` returns a value derived from the optimized path.
- `foo2` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O -fdump-tree-ifcombine-details-blocks.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "optimizing bits or bits test" "ifcombine" } } */, /* { dg-final { scan-tree-dump "optimizing double bit test" "ifcombine" } } */, and /* { dg-final { scan-tree-dump-not "Invalid sum" "ifcombine" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: -fdump-tree-ifcombine-details-blocks.
- Key final assertions: { dg-final { scan-tree-dump "optimizing bits or bits test" "ifcombine" } }, { dg-final { scan-tree-dump "optimizing double bit test" "ifcombine" } }, and { dg-final { scan-tree-dump-not "Invalid sum" "ifcombine" } }.
