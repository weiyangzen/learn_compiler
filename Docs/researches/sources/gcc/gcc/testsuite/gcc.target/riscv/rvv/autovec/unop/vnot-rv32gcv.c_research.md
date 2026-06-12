# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vnot-rv32gcv.c

## Purpose
Compile-only RVV code-generation test for vectorized bitwise complement loops.

## Important APIs/Data Structures
The wrapper includes the shared template and checks that GCC emits `vnot.v` once per generated worker, for a total scan count of eight.

## Control Flow
There is no runtime logic. The test just compiles the template under either RV32GCV or RV64GCV and scans the resulting assembler.

## Dependencies
Headers/includes: `vnot-template.h`. Key test options: `-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl`.

## Integration Points
The file is an integration shim between `vnot-template.h` and the DejaGnu assembly scanner.

## Risks
As with the other scan-only wrappers, equivalent lowering patterns could change the mnemonic count and fail the test even when semantics remain correct.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl`. Scan/build signals: scan-assembler-times {\tvnot\.v} 8
