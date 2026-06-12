# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/useless-1.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tree-SSA optimization behavior. The main exercised entry points are foo, and the harness uses `-O1` plus `-fdump-tree-gimple` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: There should be three gotos in the dump.  If one was removed in the loop exit condition, it would be re-introduced during

## Important APIs/Data Structures
- Function definitions: foo.

## Control Flow
- The executable kernel uses `for` loops to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` iterates to expose loop transformations.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O1 -fdump-tree-gimple.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "goto" 3 "gimple"} } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O1.
- Tree dump / statistics outputs requested: -fdump-tree-gimple.
- Key final assertions: { dg-final { scan-tree-dump-times "goto" 3 "gimple"} }.
