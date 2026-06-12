# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-95.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are foo and bar, and the harness uses `-O2` plus `-fdump-tree-fre1-details and -fdump-tree-optimized` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR100112 and dups. We should elide the redundant store in foo, in bar it is not redundant since

## Important APIs/Data Structures
- Function definitions: foo and bar.

## Control Flow
- The file is intentionally small; control flow is kept minimal so one optimizer decision dominates the observable dump output.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-fre1-details -fdump-tree-optimized.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Deleted redundant store c = footem" "fre1" } } */ and /* { dg-final { scan-tree-dump "c = bartem" "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-fre1-details and -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump "Deleted redundant store c = footem" "fre1" } } and { dg-final { scan-tree-dump "c = bartem" "optimized" } }.
