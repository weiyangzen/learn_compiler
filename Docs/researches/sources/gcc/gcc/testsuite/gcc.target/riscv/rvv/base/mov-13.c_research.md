# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-13.c

## Purpose
Minimal compile regression around a vector copy whose destination register is explicitly clobbered by inline asm. The file exists to make sure GCC can still compile the sequence without assuming the clobbered RVV register remains valid across the asm barrier.

## Important APIs and Data Structures
The important APIs are the pinned `vint8mf8_t` register variables `v1` and `v2`, the inline asm barrier `asm volatile ("# %0"::"vr"(v1))`, and the explicit clobber `asm volatile ("#":::"v2")`. `riscv_vector.h` provides the RVV data type.

## Control Flow
The single function loads `v1`, copies it into `v2`, declares `v2` clobbered, then stores through `v2`. There is no DejaGNU body regex; the value of the test is that this exact liveness/clobber pattern reaches backend code generation at `-O3` without an ICE or invalid register assumption.

## Dependencies
Dependencies are RVV compilation via `-march=rv32gcv -mabi=ilp32d -O3`, support for pinned RVV registers, and inline-asm clobber handling in the compiler.

## Integration Points
It integrates with GCC's register liveness and reload machinery for RVV variables that cross user asm boundaries.

## Risks
The main risk is backend mishandling of the explicit `v2` clobber, which could cause wrong-code, an ICE, or an impossible reload. Because no post-pass matcher is present, a semantic regression could slip by if it still compiles.

## Test/Build Signals
The test/build signal is only successful compilation. There is no assembler scan and no runtime stage.
