# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/mask_struct_store_noseg_run-4.c

## Purpose
This file reuses the corresponding masked segmented-store runtime test under `-mno-autovec-segment`. Its job is to validate semantic equivalence when the backend is forced away from RVV segment-store lowering.

## Important APIs/Data Structures
No new functions or macros are defined here; the wrapper simply includes the base runtime test and changes the code-generation options.

## Control Flow
All control flow remains in the included runtime harness, which initializes arrays, calls the generated store functions, and validates every interleaved output position.

## Dependencies
Its direct dependency is the included sibling runtime wrapper `mask_struct_store_run-4.c`. The only new local contract is the `-mno-autovec-segment` option in the DejaGNU header.

## Integration Points
This is the fallback-lowering partner of the segmented runtime/store test pair. It keeps semantic coverage while shifting backend expectations.

## Risks
The wrapper is mechanically thin, so local risk is mostly configuration drift. If the included runtime test changes helper names or target assumptions, this wrapper inherits those changes immediately.

## Test/Build Signals
Important signals are `dg-do run { target { riscv_v`, `-mrvv-vector-bits=scalable -fno-vect-cost-model -mno-autovec-segment`. The no-segment option is the main differentiator.
