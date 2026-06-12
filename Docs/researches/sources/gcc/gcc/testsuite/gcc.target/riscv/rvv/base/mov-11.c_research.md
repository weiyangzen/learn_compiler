# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-11.c

## Purpose
Unsigned counterpart to `mov-10.c`, validating explicit register-to-register RVV move emission for `vuint*` types. The goal is to ensure the backend emits the expected `vmv?r.v` copy when assignments occur between pinned unsigned vector registers.

## Important APIs and Data Structures
Important APIs are the pinned register variables from `riscv_vector.h`, such as `vuint8mf8_t`, `vuint16m4_t`, `vuint32m8_t`, and `vuint64m8_t`, plus the `asm volatile ("# %0"::"vr"(...))` barriers that make those live ranges visible to the backend. DejaGNU `check-function-bodies` regexes describe the expected `vmv` form per function.

## Control Flow
The control flow mirrors the signed version: load into a fixed source register, anchor it, assign into a fixed destination register, store through the destination, and anchor again. The file scales that pattern across unsigned 8-bit, 16-bit, 32-bit, and 64-bit RVV modes.

## Dependencies
It depends on `-march=rv32gcv -mabi=ilp32d -O3 -fno-schedule-insns -fno-schedule-insns2`, `riscv_vector.h`, the assembler-visible inline asm barriers, and DejaGNU body matching.

## Integration Points
The integration point is the GCC RISC-V vector copy path under explicit physical-register selection. It complements the signed test by proving the same move lowering works for unsigned RVV modes.

## Risks
Any change in how GCC coalesces pinned vector assignments, orders anchor asm blocks, or names the move instruction will break this test. Because the file locks the register names, allocator and scheduler changes are especially risky here.

## Test/Build Signals
The only signal is successful compilation plus exact regex matches for the expected `vmv1r.v`, `vmv2r.v`, `vmv4r.v`, and `vmv8r.v` sequences.
