# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/structopt-2.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets struct field optimization and alias reasoning. The main exercised entry points are main, and the harness uses `-O2` plus `-fdump-tree-optimized` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Even without SRA being enabled, we should be able to eliminate every structure store and load here.

## Important APIs/Data Structures
- Function definitions: main.
- Data structures and type-level machinery include struct types a.

## Control Flow
- The file is intentionally small; control flow is kept minimal so one optimizer decision dominates the observable dump output.

## Dependencies
- External linkage points declared in the file include extern void foo (const int).

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-optimized -fno-tree-sra.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "a.e" 0 "optimized" } } */, /* { dg-final { scan-tree-dump-times "a.f" 0 "optimized" } } */, /* { dg-final { scan-tree-dump-times "a.g" 0 "optimized" } } */, and /* { dg-final { scan-tree-dump-times "b.e" 0 "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump-times "a.e" 0 "optimized" } }, { dg-final { scan-tree-dump-times "a.f" 0 "optimized" } }, { dg-final { scan-tree-dump-times "a.g" 0 "optimized" } }, and { dg-final { scan-tree-dump-times "b.e" 0 "optimized" } }.
