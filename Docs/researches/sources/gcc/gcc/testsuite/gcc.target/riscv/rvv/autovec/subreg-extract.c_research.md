# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/subreg-extract.c

## Purpose
This compile-only test targets a narrow autovectorization pattern where one extracted element from each 5-element record is broadcast into the four earlier positions of the same record. Its specific interest is subregister extraction and slide-down lowering.

## Important APIs/Data Structures
The only global data structure is `int a[35]`, preinitialized with a few values. The only function is `foo()`, which is intentionally small and loop-structured to expose a vector slice/extract optimization opportunity.

## Control Flow
The loop counts `b` backward from `4` to `0`. In each iteration it loads `a[b * 5 + 4]` into a temporary and then writes that same value to `a[b * 5 + 3]`, `+2`, `+1`, and `+0`.

## Dependencies
The file has no local includes and depends only on the RV64GCV compile options and the optimized backend. There is no runtime harness.

## Integration Points
It stands alone inside the autovec subset and is not a wrapper over another file. Its integration point is the final assembler scan for RVV slide operations.

## Risks
The test is tightly coupled to one lowering strategy: if GCC proves the same optimization with a different vector permutation sequence, the source stays correct but the scan count would need to change.

## Test/Build Signals
The primary signals are `dg-do compile`, `-O3 -march=rv64gcv_zvl256b -mabi=lp64d -mrvv-vector-bits=zvl -fno-vect-cost-model`.
