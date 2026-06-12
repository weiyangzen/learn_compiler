# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-99.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are bar and baz, and the harness uses `default optimization` plus `-fdump-tree-fre3` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Disable FRE1 because that for the sake of __builtin_object_size will not consider the equality but still valueize 'i', defeating

## Important APIs/Data Structures
- Function definitions: bar and baz.
- Data structures and type-level machinery include struct types S.
- Compiler/runtime built-ins referenced: __builtin_object_size.

## Control Flow
- `bar` returns a value derived from the optimized path.
- `baz` returns a value derived from the optimized path.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_object_size, which are part of the optimization contract under test.
- Some upstream optimization stages are intentionally disabled via -fdisable-tree-fre1 so the targeted pass is observed in isolation.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O -fdump-tree-fre3 -fdisable-tree-fre1.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "return 1;" 2 "fre3" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: -fdump-tree-fre3.
- Explicitly disabled passes: -fdisable-tree-fre1.
- Key final assertions: { dg-final { scan-tree-dump-times "return 1;" 2 "fre3" } }.
