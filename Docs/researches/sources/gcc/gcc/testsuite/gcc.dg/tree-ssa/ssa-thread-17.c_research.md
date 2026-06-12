# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-thread-17.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets jump threading across SSA CFG edges. The main exercised entry points are no user-defined functions, and the harness uses `-O2` plus `-fdump-tree-threadfull1-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: With limiting the search space we should no longer consider this path.

## Important APIs/Data Structures
- The file relies on a small set of plain C functions and DejaGnu directives rather than complex helper APIs.

## Control Flow
- The file is intentionally small; control flow is kept minimal so one optimizer decision dominates the observable dump output.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-threadfull1-details --param max-jump-thread-paths=15.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-not "SUCCESS" "threadfull1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-threadfull1-details.
- Key final assertions: { dg-final { scan-tree-dump-not "SUCCESS" "threadfull1" } }.
