# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp27.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are gen_rtx_CONST_INT, alpha_expand_prologue, and main, and the harness uses `-O2` plus `no explicit tree dump` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR middle-end/26361.

## Important APIs/Data Structures
- Function definitions: gen_rtx_CONST_INT, alpha_expand_prologue, and main.
- Notable attributes: noinline.

## Control Flow
- The executable kernel uses conditional branches, `while` loops, and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `alpha_expand_prologue` returns a value derived from the optimized path and iterates to expose loop transformations.
- `main` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `run `.
- Compiler invocation is shaped by `dg-options`: -O2 -std=gnu89.

## Risks
- The primary risk is pass-order sensitivity: unrelated canonicalization can legitimately change the dump without changing user-visible behavior, which would still break the test.

## Test/Build Signals
- `dg-do`: run .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: none.
- No file-local `dg-final` assertions are present; build/test meaning is supplied by including or companion tests.
