# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-pre-14.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets partial redundancy elimination and code hoisting. The main exercised entry points are foo, and the harness uses `-O2` plus `-fdump-tree-optimized` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: foo.
- Notable attributes: __pure__.

## Control Flow
- The executable kernel uses conditional branches to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- External linkage points declared in the file include extern __SIZE_TYPE__ strlen (const char *) __attribute__ ((__pure__)) and extern void link_error (void).

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-optimized.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times "link_error" 0 "optimized"} } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump-times "link_error" 0 "optimized"} }.
