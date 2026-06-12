# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-pre-27.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets partial redundancy elimination and code hoisting. The main exercised entry points are foo and foo2, and the harness uses `-O2` plus `-fdump-tree-pre` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We should insert the possibly trapping i/j. And here, the possibly not returning call in the same basic-block

## Important APIs/Data Structures
- Function definitions: foo and foo2.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path.
- `foo2` returns a value derived from the optimized path.

## Dependencies
- External linkage points declared in the file include extern void bar (void).

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-pre -fno-code-hoisting.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "# prephitmp" 2 "pre" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-pre.
- Key final assertions: { dg-final { scan-tree-dump-times "# prephitmp" 2 "pre" } }.
