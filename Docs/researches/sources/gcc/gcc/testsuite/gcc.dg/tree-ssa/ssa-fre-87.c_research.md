# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-87.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-fre1` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: foo.
- Compiler/runtime built-ins referenced: __builtin___memcpy_chk.

## Control Flow
- `foo` returns a value derived from the optimized path.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin___memcpy_chk, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-fre1.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "return x" "fre1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-fre1.
- Key final assertions: { dg-final { scan-tree-dump "return x" "fre1" } }.
