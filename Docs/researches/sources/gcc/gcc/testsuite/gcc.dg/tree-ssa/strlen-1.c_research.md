# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/strlen-1.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets string optimization and built-in folding. The main exercised entry points are wreg and wreg_twice, and the harness uses `-O2` plus `-fdump-tree-optimized` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We should not remove the second null character store to (base+42) address.

## Important APIs/Data Structures
- Function definitions: wreg and wreg_twice.
- Notable attributes: always_inline.

## Control Flow
- The executable kernel uses self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.

## Dependencies
- External linkage points declared in the file include extern const unsigned long base.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-optimized.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-times " ={v} 0;" 2 "optimized" } }  */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Volatile memory accesses constrain optimization freedom, so pass changes that are otherwise valid may still fail this test if side-effect ordering shifts.
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.

## Test/Build Signals
- `dg-do`: compile .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-optimized.
- Key final assertions: { dg-final { scan-tree-dump-times " ={v} 0;" 2 "optimized" } }.
