# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect_run-2.c

## Purpose
This file is the typed runtime wrapper for the fixed-length struct-vectorization harness, selecting `TYPE = uint16_t` while reusing the shared `struct_vect_run-1.c` oracle.

## Important APIs/Data Structures
Its only new API is the macro override `TYPE uint16_t` before including `struct_vect_run-1.c`. All arrays, helper functions, and tested `f2`…`g8` symbols come from the included file chain.

## Control Flow
No new control flow is introduced locally. The included runtime harness still walks every deinterleave and interleave function and validates the arithmetic progression in each output buffer.

## Dependencies
Its direct dependency is `struct_vect_run-1.c`. Through that include chain it depends on `struct_vect-1.c` and the fixed-length RVV build options.

## Integration Points
This file is the runtime partner of the matching fixed-length compile wrapper and one node in the `{uint16_t,uint32_t,uint64_t,float}` type matrix.

## Risks
Because the oracle is shared, type-specific bugs here usually mean type-width or conversion effects rather than distinct control-flow mistakes. The include layering also makes the wrapper’s meaning dependent on the shared harness remaining stable.

## Test/Build Signals
Build/run signals are `dg-do run { target { riscv_v`, `-std=c99 -mrvv-vector-bits=zvl -funroll-all-loops -fno-schedule-insns -fno-schedule-insns2`.
