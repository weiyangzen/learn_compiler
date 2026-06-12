# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vla-1.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tree-SSA optimization behavior. The main exercised entry points are foo1, and the harness uses `-O2` plus `-fdump-tree-cddce1-details and -fdump-tree-optimized` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR tree-optimization/122037 The call to __builtin_stack_save should have been removed.

## Important APIs/Data Structures
- Function definitions: foo1.
- Compiler/runtime built-ins referenced: __builtin_stack_save.
- Notable attributes: noreturn.

## Control Flow
- The file is intentionally small; control flow is kept minimal so one optimizer decision dominates the observable dump output.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_stack_save, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-optimized -fdump-tree-cddce1-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "Deleting : __builtin_stack_save" "cddce1" } } */ and /* { dg-final { scan-tree-dump-not "__builtin_stack_save " "optimized" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-cddce1-details and -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump "Deleting : __builtin_stack_save" "cddce1" } } and { dg-final { scan-tree-dump-not "__builtin_stack_save " "optimized" } }.
