# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/tailcall-2.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tail-call discovery and transformation. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-tailc-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Test provided by Richard Earnshaw in PR 14312. The test has no local call-clobbered variables.  Only the memory

## Important APIs/Data Structures
- Function definitions: foo.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-tailc-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Found tail call" 2 "tailc"} } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-tailc-details.
- Key final assertions: { dg-final { scan-tree-dump-times "Found tail call" 2 "tailc"} }.
