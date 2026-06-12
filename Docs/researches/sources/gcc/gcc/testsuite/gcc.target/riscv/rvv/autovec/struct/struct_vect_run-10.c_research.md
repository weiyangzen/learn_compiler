# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect_run-10.c

## Purpose
This file is the typed runtime wrapper for the scalable struct-vectorization harness, selecting `TYPE = _Float16` and `ITYPE = int16_t` with `N = 46`.

## Important APIs/Data Structures
Its local API is the macro override set before including `struct_vect_run-6.c`: `TYPE`, `ITYPE`, and optionally `N`. The included harness then provides the arrays, helpers, and calls into `f2`…`g8` with a runtime trip count.

## Control Flow
No new executable control flow is defined here. The included runtime harness still walks each deinterleave and interleave function, fills arithmetic-progression sources, and checks exact output progressions.

## Dependencies
It depends directly on `struct_vect_run-6.c` and indirectly on `struct_vect-6.c`. The DejaGNU options request scalable RVV lowering with the vector cost model disabled.

## Integration Points
This file is the runtime partner of the matching scalable compile wrapper and one node in the typed matrix spanning unsigned integers, `_Float16`, `float`, and `double`.

## Risks
The separate `ITYPE` macro means loop-index width is part of the test surface, not just element width. The `_Float16` wrapper also changes `N`, so accidental divergence between typed wrappers can alter coverage.

## Test/Build Signals
Key signals are `dg-do run { target { riscv_v && riscv_zvfh`, `-std=gnu99 -mrvv-vector-bits=scalable -fno-vect-cost-model`.
