# Research: sources/gcc/gcc/testsuite/c-c++-common/goacc/nested-reductions-2-kernels.c

## Purpose
The file is a focused GCC testsuite case for reduction semantics across nested OpenACC loops and kernels. The leading comment frames it as: Test erroneous cases of nested 'reduction' clauses. It centers on pragmas such as `#pragma acc kernels`, `#pragma acc loop reduction(+:sum)`, `#pragma acc loop // { dg-warning "nested loop in reduction needs reduction clause for .sum." }`, `#pragma acc loop reduction(+:sum)` and related variants.

## Important APIs/Data Structures
OpenACC constructs: `kernels`, `loop`, `kernels loop`; Notable clauses: `copy`, `reduction`, `collapse`; Entry points/helpers: `acc_kernels`, `acc_kernels_loop`, `acc_kernels_reduction`.

## Control Flow
Defines 3 functions (`acc_kernels`, `acc_kernels_loop`, `acc_kernels_reduction`). Exercises OpenACC constructs `loop` x87, `kernels loop` x2, `kernels` x1. Control skeleton contains 92 `for` loops. DejaGnu annotations add 86 warning assertions.

## Dependencies
Runs under the GCC DejaGnu testsuite and depends on OpenACC front-end parsing/lowering.

## Integration Points
Lives in `gcc/testsuite/c-c++-common/goacc`, so it feeds shared C/C++ OpenACC regression coverage; Cross-references sibling or related tests such as `gfortran.dg/goacc/nested-reductions-2-kernels.f90`.

## Risks
Warning production is fragile across optimization and data-flow changes; parallelization heuristics and kernels decomposition can change with optimization passes, affecting notes, dumps, or function outlining.

## Test/Build Signals
86 warnings.
