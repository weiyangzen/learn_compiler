# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-sink-16.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets statement sinking into profitable branches or blocks. The main exercised entry points are f, and the harness uses `-O2` plus `-fdump-tree-optimized and -fdump-tree-sink` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Note PRE and DOM jump threading rotate the loop and blocks the sinking opportunity.

## Important APIs/Data Structures
- Function definitions: f.
- Compiler/runtime built-ins referenced: __builtin_ffs.

## Control Flow
- The executable kernel uses `for` loops to create the SSA shapes that the target pass should rewrite or preserve.
- `f` returns a value derived from the optimized path and iterates to expose loop transformations.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_ffs, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fno-tree-pre -fno-tree-dominator-opts -fdump-tree-sink -fdump-tree-optimized.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Sinking j_. = __builtin_ffs" "sink1" } } */ and /* { dg-final { scan-tree-dump "return 2;" "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized and -fdump-tree-sink.
- Key final assertions: { dg-final { scan-tree-dump "Sinking j_. = __builtin_ffs" "sink1" } } and { dg-final { scan-tree-dump "return 2;" "optimized" } }.
