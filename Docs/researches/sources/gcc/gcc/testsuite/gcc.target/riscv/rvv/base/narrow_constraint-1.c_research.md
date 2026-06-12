# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/narrow_constraint-1.c

## Purpose
High-pressure RVV narrowing-conversion regression for signed integer data. It exercises `vncvt_x_x_w` from 16-bit vectors into narrower 8-bit vectors across masked, tail-undisturbed, looped, and repeated-live-range scenarios to ensure the allocator respects the backend's narrow register constraints.

## Important APIs and Data Structures
The file includes `riscv_vector.h` and uses signed RVV intrinsics such as `__riscv_vle16_v_i16mf4`, `__riscv_vle16_v_i16m2`, `__riscv_vncvt_x_x_w_i8mf8`, `__riscv_vncvt_x_x_w_i8m1_tu`, `__riscv_vlm_v_b64`, and `__riscv_vlm_v_b8`. Important live data structures are the paired source and destination vector types (`vint16mf4_t` to `vint8mf8_t`, `vint16m2_t` to `vint8m1_t`) and the mask types controlling masked narrowing.

## Control Flow
The file is organized as many straight-line helper functions plus several loops that keep wide sources, narrow destinations, masks, and unrelated vectors live at once. Earlier comment blocks indicate the intended allocator shape, such as keeping loads at the top register end and making the narrowing source and destination share the constrained register when possible.

## Dependencies
Dependencies are RVV compilation with `-march=rv32gcv -mabi=ilp32d -O3 -fno-sched-pressure`, `riscv_vector.h`, and the RISC-V backend's implementation of narrowing conversion constraints.

## Integration Points
It integrates with GCC's RTL register allocation and RVV intrinsic expansion, especially the parts that model overlapping source and destination constraints for narrow operations.

## Risks
This file is sensitive to any allocator change that inserts extra copies or uses CSR-based spills to satisfy the constraint. That is why it explicitly checks for the absence of both `vmv` and `csrr` in the final assembler.

## Test/Build Signals
The build signal is compile-only plus `scan-assembler-not {vmv}` and `scan-assembler-not {csrr}`. Passing indicates GCC satisfied the narrow conversion constraints without extra vector moves or CSR traffic.
