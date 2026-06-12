# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/tailcall-7.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tail-call discovery and transformation. The main exercised entry points are g1, g2, g3, g4, g5, and g6, and the harness uses `-O2` plus `-fdump-tree-tailc-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Tail call. Not a tail call.

## Important APIs/Data Structures
- Function definitions: g1, g2, g3, g4, g5, g6, g7, g8, g9, and g10.
- Data structures and type-level machinery include struct types s.

## Control Flow
- `g4` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile { target trampolines `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-tailc-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Found tail call" 5 "tailc" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Target-specific gating means behavior may intentionally differ across architectures or ABI configurations.

## Test/Build Signals
- `dg-do`: compile { target trampolines .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-tailc-details.
- Key final assertions: { dg-final { scan-tree-dump-times "Found tail call" 5 "tailc" } }.
