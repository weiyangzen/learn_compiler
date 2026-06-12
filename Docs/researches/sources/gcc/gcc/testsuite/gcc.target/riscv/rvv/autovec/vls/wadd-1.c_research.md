# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/wadd-1.c

## Purpose
This compile-only RVV autovec test validates widening add recognition across many fixed-length vector sizes and signedness combinations, using dump checks to ensure the loops are fully vectorized.

## Important APIs/Data Structures
Important APIs are the macro expansions or included bodies rooted in DEF_OP_WVV. Within this file, the visible type matrix is int8_t -> int16_t (+), int16_t -> int32_t (+), int32_t -> int64_t (+), uint8_t -> uint16_t (+), uint16_t -> uint32_t (+), uint32_t -> uint64_t (+); the visible lane-count matrix is 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048. These declarations are intentionally repetitive so the tests can cover many fixed-length RVV modes with minimal handwritten code.

## Control Flow
The file is mostly a matrix of macro instantiations. Every expansion creates a loop-shaped kernel for one lane count and type pair. Compilation at `-O3` should fold the scalar-looking loop into the targeted widening RVV operation across all declared mode combinations, with dump checks guarding against missed vectorization.

## Dependencies
Local includes: `def.h` Primary test options: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -fdump-tree-optimized`

## Integration Points
The file integrates into the GCC DejaGnu testsuite as a single compile-only or run test. Its macro matrix broadens coverage across element widths and vector lengths while the `dg-final` directives connect the source pattern to a precise backend code-generation contract.

## Risks
Main risks are backend instruction-selection regressions, cost-model changes that alter whether vectorization is considered profitable, and fragile assembler-count expectations when surrounding optimization pipelines change. Because this file enumerates many mode combinations, a single backend change can break only part of the matrix while leaving other modes green, so partial regressions are easy to miss without the per-file breadth.

## Test/Build Signals
Test mode is `compile`. expects `vwadd\.vv` exactly 27 time(s); expects `vwaddu\.vv` exactly 27 time(s); forbids `csrr` in the final assembly; checks optimized dump `optimized` does not retain `1,1`; checks optimized dump `optimized` does not retain `2,2`; checks optimized dump `optimized` does not retain `4,4`; checks optimized dump `optimized` does not retain `16,16`; checks optimized dump `optimized` does not retain `32,32`; checks optimized dump `optimized` does not retain `64,64`; checks optimized dump `optimized` does not retain `128,128`; checks optimized dump `optimized` does not retain `256,256`; checks optimized dump `optimized` does not retain `512,512`; checks optimized dump `optimized` does not retain `1024,1024`; checks optimized dump `optimized` does not retain `2048,2048`; checks optimized dump `optimized` does not retain `4096,4096`.
