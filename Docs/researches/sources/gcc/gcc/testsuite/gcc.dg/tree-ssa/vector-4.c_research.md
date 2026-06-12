# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vector-4.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets vector lowering, vector SSA, or vector profile maintenance. The main exercised entry points are vs, and the harness uses `-O1` plus `-fdump-tree-gimple` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: The compound literal should be placed directly in the vec_perm.

## Important APIs/Data Structures
- Function definitions: vs.
- Compiler/runtime built-ins referenced: __builtin_shuffle.
- Notable attributes: mode (SI and vector_size (16.

## Control Flow
- `vs` returns a value derived from the optimized path.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_shuffle, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -w -O1 -fdump-tree-gimple.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "VEC_PERM_EXPR <a(?:\\.0)?, b(?:\\.1)?, { 0, 4, 1, 5 }>;" 1 "gimple" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O1.
- Tree dump / statistics outputs requested: -fdump-tree-gimple.
- Key final assertions: { dg-final { scan-tree-dump-times "VEC_PERM_EXPR <a(?:\\.0)?, b(?:\\.1)?, { 0, 4, 1, 5 }>;" 1 "gimple" } }.
