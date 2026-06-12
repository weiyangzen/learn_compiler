# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-lim-25.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets loop invariant motion and store/load motion. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-lim2-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Because *(long *)&x may trap we have to preserve execution and only hoist it from the innermost loop (after the header check).

## Important APIs/Data Structures
- Function definitions: foo.

## Control Flow
- The executable kernel uses `for` loops to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path and iterates to expose loop transformations.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-lim2-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-not "out of loop 1" "lim2" } } */ and /* { dg-final { scan-tree-dump "out of loop 2" "lim2" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-lim2-details.
- Key final assertions: { dg-final { scan-tree-dump-not "out of loop 1" "lim2" } } and { dg-final { scan-tree-dump "out of loop 2" "lim2" } }.
