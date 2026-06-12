# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-pre-21.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets partial redundancy elimination and code hoisting. The main exercised entry points are NumSift, and the harness uses `-O2` plus `-fdump-tree-pre` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: There should be only two loads left. xfail: PR tree-optimization/58169

## Important APIs/Data Structures
- Function definitions: NumSift.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `NumSift` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-pre.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "= \\\*\[^\n;\]*;" 2 "pre" { xfail { ! size32plus } } } } */ /* xfail: PR tree-optimization/58169 */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-pre.
- Key final assertions: { dg-final { scan-tree-dump-times "= \\\*\[^\n;\]*;" 2 "pre" { xfail { ! size32plus } } } } */ /* xfail: PR tree-optimization/58169.
