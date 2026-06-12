# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/compress-6.c

## Purpose
Compile-only test for lowering selected `__builtin_shufflevector` patterns into RVV compress-style permutations at VLMax. Each file changes vector width, element type mix, and mask density to probe different lowering boundaries.

## Important APIs/Data Structures
Important data structures are the GNU vector typedefs `vnx128i`, `vnx64i`, `vnx32i`, `vnx16i`, `vnx128ui`, `vnx64ui`, `vnx32ui`, `vnx16ui`, `vnx64f`, `vnx32f`, and 1 more. The file defines `0` shuffle workers using `__builtin_shufflevector` plus mask macros such as `MASK_4`, `MASK_8`, `MASK_16`, `MASK_32`, `MASK_64`, `MASK_128`.

## Control Flow
Each worker returns a new vector assembled from two vector operands according to a constant lane mask. DejaGnu compiles the file at `O3` and then checks whether GCC lowered those constant masks into the expected compress sequence.

## Dependencies
Headers/includes: `stdint-gcc.h`. Key test options: `-march=rv64gcv_zvfh -mabi=lp64d -O3 -mrvv-vector-bits=zvl`.

## Integration Points
These files are backend pattern tests tied to RV64GCV, often with `_Float16` coverage enabled through `zvfh`. Their runtime integration is through separately listed `compress_run-*.c` companions.

## Risks
Mask-based shuffle lowering is a moving backend target. A pattern that still computes the right result may fail these tests if the backend stops using `vcompress.vm` or changes the number of support instructions like `vslideup`.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-march=rv64gcv_zvfh -mabi=lp64d -O3 -mrvv-vector-bits=zvl`. Scan/build signals: scan-assembler-times {\tvcompress.vm} 11
