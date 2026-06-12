# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp-unreachable.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are func, and the harness uses `-O2` plus `-fdump-tree-optimized-alias, -fdump-tree-vrp1, and -fdump-tree-vrp2` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: func.
- Compiler/runtime built-ins referenced: __builtin_unreachable.

## Control Flow
- The executable kernel uses conditional branches and unreachable edges to create the SSA shapes that the target pass should rewrite or preserve.
- `func` marks impossible edges explicitly.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_unreachable, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-vrp1 -fdump-tree-vrp2 -fdump-tree-optimized-alias.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-not "dead" "vrp1" } } */, /* { dg-final { scan-tree-dump-times "builtin_unreachable" 1 "vrp1" } } */, /* { dg-final { scan-tree-dump-not "builtin_unreachable" "vrp2" } } */, and /* { dg-final { scan-tree-dump-times "fff8 VALUE 0x0" 2 "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- The observable result assumes GCC preserves the intended distinction between provably dead paths and runtime traps; changes in VRP or CFG cleanup can invalidate the exact dump pattern.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized-alias, -fdump-tree-vrp1, and -fdump-tree-vrp2.
- Key final assertions: { dg-final { scan-tree-dump-not "dead" "vrp1" } }, { dg-final { scan-tree-dump-times "builtin_unreachable" 1 "vrp1" } }, { dg-final { scan-tree-dump-not "builtin_unreachable" "vrp2" } }, and { dg-final { scan-tree-dump-times "fff8 VALUE 0x0" 2 "optimized" } }.
