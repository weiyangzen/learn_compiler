# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/wred-3.c

## Purpose
This test validates widening reduction recognition for fixed-length RVV loops, covering integer and floating-point accumulation forms depending on the file.

## Important APIs/Data Structures
Important APIs are the macro expansions or included bodies rooted in no direct macro invocations; behavior comes from an included test body. Within this file, the visible type matrix is type coverage is inherited from included sources or local helper definitions; the visible lane-count matrix is no explicit lane-count matrix in this file. These declarations are intentionally repetitive so the tests can cover many fixed-length RVV modes with minimal handwritten code.

## Control Flow
The file is mostly a matrix of macro instantiations. Every expansion creates a loop-shaped kernel for one lane count and type pair. Compilation at `-O3` should fold the scalar-looking loop into the targeted widening RVV operation across all declared mode combinations, with dump checks guarding against missed vectorization.

## Dependencies
Local includes: `wred-2.c` Primary test options: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -fdump-tree-optimized`

## Integration Points
This file integrates with `wred-2.c` by reusing its floating-point widening reduction kernels and altering only the assembler expectation from unordered to ordered reduction. That makes it a paired regression check for instruction selection rather than source semantics.

## Risks
Main risks are backend instruction-selection regressions, cost-model changes that alter whether vectorization is considered profitable, and fragile assembler-count expectations when surrounding optimization pipelines change. Because this file enumerates many mode combinations, a single backend change can break only part of the matrix while leaving other modes green, so partial regressions are easy to miss without the per-file breadth.

## Test/Build Signals
Test mode is `compile`. expects `vfwredosum\.vs` exactly 17 time(s); forbids `csrr` in the final assembly; checks optimized dump `optimized` does not retain `1,1`; checks optimized dump `optimized` does not retain `2,2`; checks optimized dump `optimized` does not retain `4,4`; checks optimized dump `optimized` does not retain `16,16`; checks optimized dump `optimized` does not retain `32,32`; checks optimized dump `optimized` does not retain `64,64`; checks optimized dump `optimized` does not retain `128,128`; checks optimized dump `optimized` does not retain `256,256`; checks optimized dump `optimized` does not retain `512,512`; checks optimized dump `optimized` does not retain `1024,1024`; checks optimized dump `optimized` does not retain `2048,2048`; checks optimized dump `optimized` does not retain `4096,4096`.
