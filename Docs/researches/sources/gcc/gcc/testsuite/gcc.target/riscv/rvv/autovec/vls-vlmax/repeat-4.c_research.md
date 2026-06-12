# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat-4.c

## Purpose
This compile-only test checks repetition of two floating-point scalars across `sf` vectors. It validates that the backend uses direct vector moves efficiently for repeated float patterns.

## Important APIs/Data Structures
The file defines `vnx4sf`, `vnx8sf`, `vnx16sf`, and `vnx32sf`, and provides four `f_vnx*sf` functions. Each function creates a vector literal alternating `a` and `b` and stores it through a `float *out`.

## Control Flow
Each helper is straight-line and simply stores a repeated vector literal. The only build assertion is that the assembly contains four `vmv.v.x` instructions.

## Dependencies
It depends on `<stdint-gcc.h>`, GCC vector initialization, and RV64GCV compilation. `noipa` keeps codegen visible.

## Integration Points
This file broadens the repetition suite beyond integer bytes by covering floating-point vectors. `repeat_run-4.c` provides the runtime semantic counterpart.

## Risks
The assembler check is minimal and does not constrain how each float scalar is prepared before insertion. Because only `sf` vectors are covered, it does not generalize to `df` or integer element repetition.

## Test/Build Signals
Compilation passes when four `vmv.v.x` instructions are present. There is no runtime harness in this file.
