# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/tailcall-9.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tail-call discovery and transformation. The main exercised entry points are f, g, and foo, and the harness uses `-O2` plus `-fdump-tree-tailc-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: f, g, and foo.
- Notable attributes: noinline.

## Control Flow
- The executable kernel uses conditional expressions and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `f` returns a value derived from the optimized path.
- `g` returns a value derived from the optimized path.
- `foo` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-tailc-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Found tail call" "tailc" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-tailc-details.
- Key final assertions: { dg-final { scan-tree-dump "Found tail call" "tailc" } }.
