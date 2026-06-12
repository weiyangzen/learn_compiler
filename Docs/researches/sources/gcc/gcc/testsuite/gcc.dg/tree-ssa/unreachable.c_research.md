# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/unreachable.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets control-flow simplification around exceptional or unreachable states. The main exercised entry points are bad_boy and main, and the harness uses `-O1` plus `-fdump-tree-optimized` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: bad_boy and main.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `main` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O1 -fdump-tree-optimized -fdelete-null-pointer-checks.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-not "bad_boy" "optimized" { target { ! keeps_null_pointer_checks } } } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O1.
- Tree dump / statistics outputs requested: -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump-not "bad_boy" "optimized" { target { ! keeps_null_pointer_checks } } } }.
