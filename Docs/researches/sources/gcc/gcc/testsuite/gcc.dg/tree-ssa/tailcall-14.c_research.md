# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/tailcall-14.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tail-call discovery and transformation. The main exercised entry points are my_func, my_func1, and my_func2, and the harness uses `-O2` plus `-fdump-tree-tailc-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR tree-optimization/67797

## Important APIs/Data Structures
- Function definitions: my_func, my_func1, and my_func2.
- Compiler/runtime built-ins referenced: __builtin_memcpy and __builtin_memset.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `my_func` returns a value derived from the optimized path.
- `my_func1` returns a value derived from the optimized path.
- `my_func2` returns a value derived from the optimized path.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_memcpy and __builtin_memset, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-tailc-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Found tail call" 4 "tailc"} } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-tailc-details.
- Key final assertions: { dg-final { scan-tree-dump-times "Found tail call" 4 "tailc"} }.
