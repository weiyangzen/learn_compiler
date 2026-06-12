# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-61.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are test1, test2, test3, test4, and main, and the harness uses `default optimization` plus `-fdump-tree-fre1-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: test1, test2, test3, test4, and main.
- Data structures and type-level machinery include struct types A.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `link { target natural_alignment_32 `.
- Compiler invocation is shaped by `dg-options`: -O -fdump-tree-fre1-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Replaced \\\*p" 3 "fre1" } } */, /* { dg-final { scan-tree-dump-times "Replaced p_.\\(D\\)->" 2 "fre1" } } */, and /* { dg-final { scan-tree-dump-times "Deleted redundant store a\\\[0\\\]" 2 "fre1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Target-specific gating means behavior may intentionally differ across architectures or ABI configurations.

## Test/Build Signals
- `dg-do`: link { target natural_alignment_32 .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: -fdump-tree-fre1-details.
- Key final assertions: { dg-final { scan-tree-dump-times "Replaced \\\*p" 3 "fre1" } }, { dg-final { scan-tree-dump-times "Replaced p_.\\(D\\)->" 2 "fre1" } }, and { dg-final { scan-tree-dump-times "Deleted redundant store a\\\[0\\\]" 2 "fre1" } }.
