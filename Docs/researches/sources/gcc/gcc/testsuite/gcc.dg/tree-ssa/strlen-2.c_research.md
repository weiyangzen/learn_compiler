# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/strlen-2.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets string optimization and built-in folding. The main exercised entry points are f3, and the harness uses `-O2` plus `-fdump-tree-strlen` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: f3.
- Compiler/runtime built-ins referenced: __builtin_strlen.

## Control Flow
- The file is intentionally small; control flow is kept minimal so one optimizer decision dominates the observable dump output.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_strlen, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-strlen.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "strlen" 0 "strlen1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-strlen.
- Key final assertions: { dg-final { scan-tree-dump-times "strlen" 0 "strlen1" } }.
