# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat-2.c

## Purpose
This compile-only repetition test extends the scalar-pattern workload to four-byte cycles `a,b,c,d`. It verifies efficient construction of repeated 4-lane motifs in byte vectors from 8 to 128 bytes.

## Important APIs/Data Structures
The file defines `vnx8qi` through `vnx128qi` and functions `f_vnx8qi` through `f_vnx128qi`. Each helper builds a vector literal repeating the argument quartet and stores it to memory.

## Control Flow
Each function directly materializes a vector initializer and stores it. The final assembler checks expect five `vmv.v.x` instructions plus fifteen `slli` and fifteen `or` instructions.

## Dependencies
It depends on `<stdint-gcc.h>`, GCC vector literal support, and RV32GCV compilation. `noipa` stabilizes function code for the instruction-count checks.

## Integration Points
This file is paired with `repeat_run-2.c` for semantic verification. It raises the repetition width from 2 elements to 4, testing whether the backend continues to build compact packed scalars before vector insertion.

## Risks
Only byte vectors are tested, and the instruction count assumes a specific scalar-composition approach. Alternative but correct lowering could require the scan expectations to be updated.

## Test/Build Signals
The compile-only success signal is the expected 5 `vmv.v.x`, 15 `slli`, and 15 `or` counts in the assembly.
