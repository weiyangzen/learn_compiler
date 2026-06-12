# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-84.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are foo, and the harness uses `default optimization` plus `-fdump-tree-fre1` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: The shadowed non-constant assign to v[0][1] shouldn't prevent us from value-numbering the load to a constant.

## Important APIs/Data Structures
- Function definitions: foo.
- Notable attributes: vector_size(16.

## Control Flow
- The file is intentionally small; control flow is kept minimal so one optimizer decision dominates the observable dump output.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O -fdump-tree-fre1.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "\\*dst_\[0-9\]*\\\(D\\) = { 1, 0, 2, 3 };" "fre1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: -fdump-tree-fre1.
- Key final assertions: { dg-final { scan-tree-dump "\\*dst_\[0-9\]*\\\(D\\) = { 1, 0, 2, 3 };" "fre1" } }.
