# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-pre-2.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets partial redundancy elimination and code hoisting. The main exercised entry points are motion_test1, and the harness uses `-O2` plus `-fdump-tree-pre-stats` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We should eliminate one computation of data_0 + data_3 along the main path.  We cannot re-associate v * t * u due to undefined

## Important APIs/Data Structures
- Function definitions: motion_test1.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `motion_test1` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fno-code-hoisting -fdump-tree-pre-stats.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Eliminated: 2" 1 "pre" { xfail *-*-* } } } */ and /* { dg-final { scan-tree-dump-times "Eliminated: 1" 1 "pre" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-pre-stats.
- Key final assertions: { dg-final { scan-tree-dump-times "Eliminated: 2" 1 "pre" { xfail *-*-* } } } and { dg-final { scan-tree-dump-times "Eliminated: 1" 1 "pre" } }.
