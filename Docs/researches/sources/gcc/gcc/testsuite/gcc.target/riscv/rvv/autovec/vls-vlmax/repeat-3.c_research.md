# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat-3.c

## Purpose
This compile-only test increases the repetition motif to eight byte scalars on RV64GCV. It verifies how the backend constructs large repeated byte patterns when more source scalars can be packed in a 64-bit register.

## Important APIs/Data Structures
The file defines `vnx16qi`, `vnx32qi`, `vnx64qi`, and `vnx128qi` and generates helpers `f_vnx16qi` through `f_vnx128qi`. Each helper repeats the eight scalar arguments twice, four times, eight times, or sixteen times depending on vector size.

## Control Flow
Each function builds a literal repeated vector and stores it. The assembler checks expect four `vmv.v.x`, twenty-eight `slli`, and twenty-eight `or` instructions.

## Dependencies
Dependencies include `<stdint-gcc.h>`, GCC vector initializers, and RV64GCV compilation with `-mabi=lp64d`. `noipa` is again used to anchor function bodies.

## Integration Points
This source forms the compile-half of the eight-scalar repetition pair, with `repeat_run-3.c` verifying values. It exercises a different scalar-pack capacity than the RV32-based repetition tests.

## Risks
The test is tuned to one packing strategy and may be brittle if the backend learns a shorter equivalent sequence. Coverage is limited to byte vectors and does not address mixed element types.

## Test/Build Signals
Successful compilation requires exactly four `vmv.v.x`, twenty-eight `slli`, and twenty-eight `or` matches in the assembler.
