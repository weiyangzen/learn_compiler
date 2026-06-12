# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-lim-14.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets loop invariant motion and store/load motion. The main exercised entry points are foo and main, and the harness uses `-O2` plus `-fdump-tree-lim-details` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: foo and main.
- Data structures and type-level machinery include typedefs A and B and at least one union-based view conversion.
- Notable attributes: noinline,noclone.

## Control Flow
- The executable kernel uses conditional branches, `for` loops, and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` iterates to expose loop transformations.
- `main` returns a value derived from the optimized path.

## Dependencies
- External linkage points declared in the file include extern void abort().

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-lim-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Executing store motion of \\*p" "lim2" } } */ and /* { dg-final { scan-tree-dump "Executing store motion of \\*r" "lim2" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-lim-details.
- Key final assertions: { dg-final { scan-tree-dump "Executing store motion of \\*p" "lim2" } } and { dg-final { scan-tree-dump "Executing store motion of \\*r" "lim2" } }.
