# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-sink-17.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets statement sinking into profitable branches or blocks. The main exercised entry points are my_f, and the harness uses `-O2` plus `-fdump-tree-sink-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR tree-optimization/97307 We should sink the call to pure_f to the if block.

## Important APIs/Data Structures
- Function definitions: my_f.
- Notable attributes: pure.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `my_f` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-sink-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Sinking # VUSE" "sink1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-sink-details.
- Key final assertions: { dg-final { scan-tree-dump "Sinking # VUSE" "sink1" } }.
