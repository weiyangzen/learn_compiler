# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-sink-23.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets statement sinking into profitable branches or blocks. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-sink1-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: foo.
- Data structures and type-level machinery include struct types S.
- Notable attributes: noreturn.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-sink1-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Sinking.*s.y" "sink1" } } */ and /* { dg-final { scan-tree-dump "Sinking.*s.x" "sink1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-sink1-details.
- Key final assertions: { dg-final { scan-tree-dump "Sinking.*s.y" "sink1" } } and { dg-final { scan-tree-dump "Sinking.*s.x" "sink1" } }.
