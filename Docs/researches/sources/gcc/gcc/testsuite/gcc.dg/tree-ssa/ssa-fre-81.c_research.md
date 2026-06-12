# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-81.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are main, and the harness uses `-O2` plus `-fdump-tree-fre1-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: main.
- Data structures and type-level machinery include struct types a and b.
- Compiler/runtime built-ins referenced: __builtin_abort and __builtin_constant_p.

## Control Flow
- The executable kernel uses conditional branches, `for` loops, and runtime self-check aborts to create the SSA shapes that the target pass should rewrite or preserve.
- `main` returns a value derived from the optimized path, asserts behavior at runtime with `__builtin_abort`, and iterates to expose loop transformations.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_abort and __builtin_constant_p, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-fre1-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Replaced __builtin_constant_p \\\(\[^)\]*\\\) with 1" "fre1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- The observable result assumes GCC preserves the intended distinction between provably dead paths and runtime traps; changes in VRP or CFG cleanup can invalidate the exact dump pattern.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-fre1-details.
- Key final assertions: { dg-final { scan-tree-dump "Replaced __builtin_constant_p \\\(\[^)\]*\\\) with 1" "fre1" } }.
