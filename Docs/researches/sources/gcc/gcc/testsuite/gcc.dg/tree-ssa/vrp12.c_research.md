# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp12.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are foo and main, and the harness uses `default optimization` plus `no explicit tree dump` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: VRP was incorrectly folding this to if (1).

## Important APIs/Data Structures
- Function definitions: foo and main.
- Compiler/runtime built-ins referenced: __builtin_abs.

## Control Flow
- The executable kernel uses conditional branches and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path.

## Dependencies
- External linkage points declared in the file include extern void link_error (void).
- It depends on GCC-recognized built-ins such as __builtin_abs, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `link `.

## Risks
- The primary risk is pass-order sensitivity: unrelated canonicalization can legitimately change the dump without changing user-visible behavior, which would still break the test.

## Test/Build Signals
- `dg-do`: link .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: none.
- No file-local `dg-final` assertions are present; build/test meaning is supplied by including or companion tests.
