# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/switch-3.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets switch lowering and simplification. The main exercised entry points are cipher_to_alg, and the harness uses `-O2` plus `-fdump-tree-switchlower1` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: cipher_to_alg.

## Control Flow
- The executable kernel uses `switch` dispatch to create the SSA shapes that the target pass should rewrite or preserve.
- `cipher_to_alg` returns a value derived from the optimized path and branches through a switch table.

## Dependencies
- Some upstream optimization stages are intentionally disabled via -fdisable-tree-switchconv so the targeted pass is observed in isolation.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `implicit compile-only execution`.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-switchlower1 -fdisable-tree-switchconv.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "if \\(cipher\[^\n ]*" 12 "switchlower1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: implicit compile-only execution.
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-switchlower1.
- Explicitly disabled passes: -fdisable-tree-switchconv.
- Key final assertions: { dg-final { scan-tree-dump-times "if \\(cipher\[^\n ]*" 12 "switchlower1" } }.
