# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp02.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-vrp1` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We should fold this to 'if (1)' but the assertion for 'p == q' was overwriting the assertion 'p != 0' from the first dereference

## Important APIs/Data Structures
- Function definitions: foo.
- Data structures and type-level machinery include struct types A.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path.

## Dependencies
- Some upstream optimization stages are intentionally disabled via -fdisable-tree-evrp so the targeted pass is observed in isolation.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-vrp1 -fdelete-null-pointer-checks -fdisable-tree-evrp -fno-thread-jumps.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "Folding predicate p_.*to 1" 1 "vrp1" { target { ! keeps_null_pointer_checks } } } } */ and /* { dg-final { scan-tree-dump-times "Folding predicate p_.*to 1" 0 "vrp1" { target {   keeps_null_pointer_checks } } } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-vrp1.
- Explicitly disabled passes: -fdisable-tree-evrp.
- Key final assertions: { dg-final { scan-tree-dump-times "Folding predicate p_.*to 1" 1 "vrp1" { target { ! keeps_null_pointer_checks } } } } and { dg-final { scan-tree-dump-times "Folding predicate p_.*to 1" 0 "vrp1" { target {   keeps_null_pointer_checks } } } }.
