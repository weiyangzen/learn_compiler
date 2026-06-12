# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/struct-aliasing-1.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets struct field optimization and alias reasoning. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-fre1-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: foo.
- Data structures and type-level machinery include struct types S.
- Notable attributes: noinline.

## Control Flow
- `foo` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-fre1-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Replaced\[^\n\]*with i_." "fre1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-fre1-details.
- Key final assertions: { dg-final { scan-tree-dump "Replaced\[^\n\]*with i_." "fre1" } }.
