# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/vrp47.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets value range propagation and related range-folding logic. The main exercised entry points are h, g, and f, and the harness uses `-O2` plus `-fdump-tree-dom2, -fdump-tree-vrp1, and -fdump-tree-vrp2` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Setting LOGICAL_OP_NON_SHORT_CIRCUIT to 0 inhibits the setcc optimizations that expose the VRP opportunity.

## Important APIs/Data Structures
- Function definitions: h, g, and f.

## Control Flow
- The executable kernel uses conditional branches and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `h` returns a value derived from the optimized path.
- `g` returns a value derived from the optimized path.
- `f` returns a value derived from the optimized path.

## Dependencies
- The test is mostly self-contained and depends only on the GCC testsuite harness plus the standard front end for the source language constructs used here.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-vrp1 -fdump-tree-dom2 -fdump-tree-vrp2 --param logical-op-non-short-circuit=1.
- Target gating or extra harness conditions appear in: "-march=i586" { target { { i?86-.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "\[xy\]\[^ \]* !=" 0 "vrp1" } } */, /* { dg-final { scan-tree-dump-times "x\[^ \]* \[|\] y" 1 "vrp1" } } */, /* { dg-final { scan-tree-dump-times "x\[^ \]* \\^ 1" 1 "vrp1" } } */, and /* { dg-final { scan-tree-dump-times " & 1;" 0 "vrp2" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Target-specific gating means behavior may intentionally differ across architectures or ABI configurations.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-dom2, -fdump-tree-vrp1, and -fdump-tree-vrp2.
- Key final assertions: { dg-final { scan-tree-dump-times "\[xy\]\[^ \]* !=" 0 "vrp1" } }, { dg-final { scan-tree-dump-times "x\[^ \]* \[|\] y" 1 "vrp1" } }, { dg-final { scan-tree-dump-times "x\[^ \]* \\^ 1" 1 "vrp1" } }, and { dg-final { scan-tree-dump-times " & 1;" 0 "vrp2" } }.
