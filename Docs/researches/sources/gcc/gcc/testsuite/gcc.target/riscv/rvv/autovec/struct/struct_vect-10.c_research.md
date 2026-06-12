# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect-10.c

## Purpose
This compile-only wrapper selects `TYPE = _Float16` and `ITYPE = int16_t` for the scalable struct-vectorization template in `struct_vect-6.c`. It checks the same interleave/deinterleave logic under a different scalar and loop-index width.

## Important APIs/Data Structures
The wrapper’s local API is its macro override set: `TYPE _Float16` and `ITYPE int16_t`. The included template then emits the `f2`…`g8` function family with a runtime `n` parameter.

## Control Flow
Local control flow is absent; all loop bodies come from the included scalable template. The wrapper’s role is type selection and therefore expected opcode-width selection.

## Dependencies
Its direct dependency is `struct_vect-6.c`. Build behavior is controlled by scalable-RVV compile options and the file-local `dg-final` scan counts.

## Integration Points
This file is one node in the scalable struct test matrix and shares its runtime oracle with the corresponding `struct_vect_run-*` wrapper.

## Risks
Differences in `ITYPE` width affect both the source-level loop counter and the compiler’s range analysis. The file therefore tests more than just element size.

## Test/Build Signals
The relevant signals are `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model`, `assembler vlseg2e16.v x1`, `assembler vlseg3e16.v x1`, `assembler vlseg4e16.v x1`, `assembler vlseg5e16.v x1`, `assembler vlseg6e16.v x1`, `assembler vlseg7e16.v x1`.
