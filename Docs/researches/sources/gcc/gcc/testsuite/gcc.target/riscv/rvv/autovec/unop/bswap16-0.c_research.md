# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/bswap16-0.c

## Purpose
This compile-only file checks RVV vectorization of 16-bit byte swap. It expects GCC to lower `__builtin_bswap16` into shift-left, shift-right, and OR operations across a vector loop.

## Important APIs/Data Structures
The executable API is generated through the unlisted helper macro invocation `TEST_UNARY_CALL(uint16_t, __builtin_bswap16)`. The embedded regex comment documents the expected core instruction sequence rather than exporting additional local helpers.

## Control Flow
The actual loop body is hidden inside the unlisted `test-math.h` macro, but from this file’s invocation it is a unary element-wise transform from input array to output array. The source itself contributes no additional branches or control structure.

## Dependencies
It includes `stdint-gcc.h` and the unlisted helper `test-math.h`, which is not analyzed here because it is outside the allowed source list. DejaGNU uses `check-function-bodies` to compare the generated function against the documented regex.

## Integration Points
This file is the compile-time partner of `bswap16-run-0.c`. Together they split codegen verification and runtime semantic verification for the same builtin.

## Risks
Because the macro body lives in an unlisted helper, this report can only infer the loop contract from the invocation and regex. The codegen check is also specific to one decomposition strategy for byte swap.

## Test/Build Signals
The important signals are `dg-do compile`, `-march=rv64gcv -mabi=lp64d -O3 -ftree-vectorize -fno-vect-cost-model -fno-schedule-insns -fno-schedule-insns2`, `check-function-bodies pseudo-assembly match`.
