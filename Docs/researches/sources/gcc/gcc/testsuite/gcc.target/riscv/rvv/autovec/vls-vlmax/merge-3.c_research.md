# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/merge-3.c

## Purpose
Compile-only test for interleaving two vectors with constant even/odd lane masks. The expected RVV lowering is a lane-wise merge rather than a generic shuffle sequence.

## Important APIs/Data Structures
The file defines vector typedefs `vnx64qi`, `vnx32hi`, `vnx16si`, `vnx8di`, `vnx64uqi`, `vnx32uhi`, `vnx16usi`, `vnx8udi`, `vnx32hf`, `vnx16sf`, `vnx8df`. plus mask macros `MASK_64`, `MASK_32`, `MASK_16`, `MASK_8`.. Workers `merge0`, `merge1`, `merge2`, `merge3`, `merge4`, `merge5`, `merge6`, `merge7`, `merge8`, `merge9`, `merge10`. all call `__builtin_shufflevector` to alternate lanes from the two inputs.

## Control Flow
Each worker constructs an output vector whose even lanes come from the first operand and odd lanes from the second operand at the matching element width. DejaGnu compiles the file and verifies the total count of `vmerge.vvm` instructions needed to cover all generated workers.

## Dependencies
Headers/includes: `stdint-gcc.h`. Key test options: `-march=rv64gcv_zvfhmin -mabi=lp64d -O3 -mrvv-vector-bits=zvl`.

## Integration Points
The series scales the same interleave pattern over many vector byte widths and type domains, including integer, unsigned integer, and floating-point forms when Zvfhmin is available.

## Risks
This is another backend-shape test. A correct alternative lowering can still fail the mnemonic count, and the larger files are especially sensitive because one missed pattern changes the aggregate count noticeably.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-march=rv64gcv_zvfhmin -mabi=lp64d -O3 -mrvv-vector-bits=zvl`. Scan/build signals: scan-assembler-times {\tvmerge.vvm} 11
