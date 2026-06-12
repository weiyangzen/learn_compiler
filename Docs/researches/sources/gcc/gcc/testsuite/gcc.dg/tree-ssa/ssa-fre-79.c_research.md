# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-79.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are main, and the harness uses `default optimization` plus `-fdump-tree-fre1` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: main.
- Data structures and type-level machinery include struct types S.
- Compiler/runtime built-ins referenced: __builtin_abort.

## Control Flow
- Control flow is written directly in GIMPLE basic-block form, so the test encodes CFG edges, PHI merges, and threading opportunities explicitly instead of relying on front-end lowering.
- `main` returns a value derived from the optimized path and asserts behavior at runtime with `__builtin_abort`.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_abort, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `run `.
- Compiler invocation is shaped by `dg-options`: -O -fgimple -fdump-tree-fre1.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-not "abort" "fre1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- The observable result assumes GCC preserves the intended distinction between provably dead paths and runtime traps; changes in VRP or CFG cleanup can invalidate the exact dump pattern.

## Test/Build Signals
- `dg-do`: run .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: -fdump-tree-fre1.
- Key final assertions: { dg-final { scan-tree-dump-not "abort" "fre1" } }.
