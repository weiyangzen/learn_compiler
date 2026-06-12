# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/tailrecursion-5.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tail-recursion elimination. The main exercised entry points are sum, fac, sq_sum, pow2m1, fib, and main, and the harness uses `-O1` plus `-fdump-tree-optimized` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: There is one call of sum in main and then 2 instances of the word in ;; Function sum (sum) and one in the function header.

## Important APIs/Data Structures
- Function definitions: sum, fac, sq_sum, pow2m1, fib, and main.

## Control Flow
- The executable kernel uses conditional branches and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `sum` returns a value derived from the optimized path.
- `fac` returns a value derived from the optimized path.
- `sq_sum` returns a value derived from the optimized path.

## Dependencies
- External linkage points declared in the file include extern void abort (void) and extern void exit (int).

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `run `.
- Compiler invocation is shaped by `dg-options`: -O1 -foptimize-sibling-calls -fdump-tree-optimized.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "\\msum\\M" 4 "optimized"} } */, /* { dg-final { scan-tree-dump-times "\\mfac\\M" 4 "optimized"} } */, /* { dg-final { scan-tree-dump-times "\\msq_sum\\M" 4 "optimized"} } */, and /* { dg-final { scan-tree-dump-times "\\mpow2m1\\M" 4 "optimized"} } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.

## Test/Build Signals
- `dg-do`: run .
- Optimization level(s): -O1.
- Tree dump / statistics outputs requested: -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump-times "\\msum\\M" 4 "optimized"} }, { dg-final { scan-tree-dump-times "\\mfac\\M" 4 "optimized"} }, { dg-final { scan-tree-dump-times "\\msq_sum\\M" 4 "optimized"} }, { dg-final { scan-tree-dump-times "\\mpow2m1\\M" 4 "optimized"} }, and { dg-final { scan-tree-dump-times "\\mfib\\M" 5 "optimized"} }.
