# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-thread-20.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets jump threading across SSA CFG edges. The main exercised entry points are foo, and the harness uses `default optimization` plus `-fdump-tree-ethread-stats` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: foo.
- Data structures and type-level machinery include struct types S.
- Compiler/runtime built-ins referenced: __builtin_puts.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_puts, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O -fdump-tree-ethread-stats.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Jumps threaded: 1" "ethread" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: -fdump-tree-ethread-stats.
- Key final assertions: { dg-final { scan-tree-dump "Jumps threaded: 1" "ethread" } }.
