# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-pre-34.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets partial redundancy elimination and code hoisting. The main exercised entry points are n, o, p, and main, and the harness uses `-Os` plus `-fdump-tree-optimized and -fdump-tree-pre-stats` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Even with main being cold we should optimize the redundant load of h which is available on all incoming edges (but none considered worth

## Important APIs/Data Structures
- Function definitions: n, o, p, and main.
- Compiler/runtime built-ins referenced: __builtin_unreachable.

## Control Flow
- The executable kernel uses conditional branches, unreachable edges, and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `n` returns a value derived from the optimized path.
- `o` returns a value derived from the optimized path.
- `p` returns a value derived from the optimized path.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_unreachable, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -Os -fdump-tree-pre-stats -fdump-tree-optimized.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Insertions: 1" "pre" } } */, /* { dg-final { scan-tree-dump "HOIST inserted: 1" "pre" } } */, /* { dg-final { scan-tree-dump "Eliminated: 3" "pre" } } */, and /* { dg-final { scan-tree-dump-not "foo" "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- The observable result assumes GCC preserves the intended distinction between provably dead paths and runtime traps; changes in VRP or CFG cleanup can invalidate the exact dump pattern.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -Os.
- Tree dump / statistics outputs requested: -fdump-tree-optimized and -fdump-tree-pre-stats.
- Key final assertions: { dg-final { scan-tree-dump "Insertions: 1" "pre" } }, { dg-final { scan-tree-dump "HOIST inserted: 1" "pre" } }, { dg-final { scan-tree-dump "Eliminated: 3" "pre" } }, and { dg-final { scan-tree-dump-not "foo" "optimized" } }.
