# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-thread-backedge.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets jump threading across SSA CFG edges. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-threadfull2-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Test that we can thread jumps across the backedge of a loop through the switch statement to a particular case.

## Important APIs/Data Structures
- Function definitions: foo.

## Control Flow
- The executable kernel uses conditional branches, `while` loops, and `switch` dispatch to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path, branches through a switch table, and iterates to expose loop transformations.

## Dependencies
- Some upstream optimization stages are intentionally disabled via -fdisable-tree-ethread, -fdisable-tree-thread1, and -fdisable-tree-thread2 so the targeted pass is observed in isolation.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdisable-tree-ethread -fdisable-tree-thread1 -fdisable-tree-thread2 -fno-tree-dominator-opts -fdump-tree-threadfull2-details.
- Pass/fold success is observed through final dump scans, especially // { dg-final { scan-tree-dump "Registering jump thread:.*normal \\(back\\)" "threadfull2" } }.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-threadfull2-details.
- Explicitly disabled passes: -fdisable-tree-ethread, -fdisable-tree-thread1, and -fdisable-tree-thread2.
- Key final assertions: { dg-final { scan-tree-dump "Registering jump thread:.*normal \\(back\\)" "threadfull2" } }.
