# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect-6.c

## Purpose
This is the scalable-trip-count base source for the struct-vectorization family. It exercises deinterleaving loads and interleaving stores over 2- to 8-field records while taking the trip count as a runtime argument.

## Important APIs/Data Structures
It defines `f2`…`f8` and `g2`…`g8` with defaults `TYPE = uint8_t` and `ITYPE = int8_t`. The signature difference from `struct_vect-1.c` is that every function takes an explicit `n` argument of type `ITYPE`.

## Control Flow
Each function is a single counted loop over `i < n`. The `f*` family extracts fields from one interleaved record into separate arrays; the `g*` family writes separate arrays back into one interleaved record.

## Dependencies
It depends only on `stdint-gcc.h` and the scalable-RVV compile options. There are no local helper includes in the base file.

## Integration Points
This base file is included by `struct_vect-7.c` through `struct_vect-12.c`, by `struct_vect_run-6.c`, and by the scalable no-segment wrappers. It is the central source definition for the scalable branch.

## Risks
The use of a configurable `ITYPE` means loop-count width is part of the test. Small signed loop types can expose different vectorizer behavior or corner cases than the fixed-length branch.

## Test/Build Signals
The main compile signals are `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model`, `assembler vlseg2e8.v x1`, `assembler vlseg3e8.v x1`, `assembler vlseg4e8.v x1`, `assembler vlseg5e8.v x1`, `assembler vlseg6e8.v x1`, `assembler vlseg7e8.v x1`.
