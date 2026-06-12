# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-94.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are fabs and f, and the harness uses `default optimization` plus `-fdump-tree-fre1` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: PR tree-optimization/79333

## Important APIs/Data Structures
- Function definitions: fabs and f.
- Compiler/runtime built-ins referenced: __builtin_fabs.
- Notable attributes: __always_inline__,__gnu_inline__ and __nothrow__ , __leaf__.

## Control Flow
- The executable kernel uses self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `fabs` returns a value derived from the optimized path.
- `f` returns a value derived from the optimized path.

## Dependencies
- External linkage points declared in the file include extern __inline __attribute__ ((__always_inline__,__gnu_inline__)).
- It depends on GCC-recognized built-ins such as __builtin_fabs, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O -ffinite-math-only -fdump-tree-fre1.
- Target gating or extra harness conditions appear in: c99_runtime } .
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump "copysign" "fre1" } } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Target-specific gating means behavior may intentionally differ across architectures or ABI configurations.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): not stated explicitly.
- Tree dump / statistics outputs requested: -fdump-tree-fre1.
- Key final assertions: { dg-final { scan-tree-dump "copysign" "fre1" } }.
