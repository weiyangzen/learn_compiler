# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect-1.c

## Purpose
This is the fixed-trip-count base source for RVV struct-style vectorization tests. It exercises both deinterleaving loads (`f2` through `f8`) and interleaving stores (`g2` through `g8`) over 2- to 8-field records.

## Important APIs/Data Structures
The key local APIs are `f2`…`f8` and `g2`…`g8`, with macro parameters `TYPE`, `NAME`, and `N` defaulting to `uint8_t`, identity naming, and `1024`. Each function operates on separate arrays that represent struct fields flattened into interleaved memory.

## Control Flow
Every function is a single counted loop over `0..N-1`. The `f*` family reads one interleaved source record and scatters its fields into separate arrays; the `g*` family performs the inverse gather from separate arrays into an interleaved destination record.

## Dependencies
It depends only on `stdint-gcc.h` and the surrounding DejaGNU compile options, which request fixed vector bits, heavy loop unrolling, and no instruction scheduling.

## Integration Points
This file is included by the typed wrappers `struct_vect-2.c` through `struct_vect-5.c`, by the runtime harness `struct_vect_run-1.c`, and by the no-segment wrappers. It is the central definition point for the fixed-length branch of the family.

## Risks
Because the file is the shared fixed-length template, any edit changes multiple tests at once. The deliberate `N=1024`, unrolling, and `vsetivli` expectations make it especially sensitive to backend heuristics.

## Test/Build Signals
Signals include `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -funroll-all-loops -fno-schedule-insns -fno-schedule-insns2`, `assembler vlseg2e8.v x8`, `assembler vlseg3e8.v x8`, `assembler vlseg4e8.v x8`, `assembler vlseg5e8.v x8`, `assembler vlseg6e8.v x8`, `assembler vlseg7e8.v x4`.
