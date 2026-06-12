# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-lim-11.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets loop invariant motion and store/load motion. The main exercised entry points are access_buf, and the harness uses `default optimization` plus `-fdump-tree-lim2-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: access_buf.
- Data structures and type-level machinery include struct types thread_param.

## Control Flow
- The executable kernel uses `for` loops to create the SSA shapes that the target pass should rewrite or preserve.
- `access_buf` iterates to expose loop transformations.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O -fprofile-arcs -fprofile-update=single -fdump-tree-lim2-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Executing store motion of __gcov0.access_buf\\\[\[12\]\\\] from loop 1" 2 "lim2" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: -fdump-tree-lim2-details.
- Key final assertions: { dg-final { scan-tree-dump-times "Executing store motion of __gcov0.access_buf\\\[\[12\]\\\] from loop 1" 2 "lim2" } }.
