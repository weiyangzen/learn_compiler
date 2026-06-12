# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/scalar_move-1.c

## Purpose
Validates scalar-to-vector or vector-to-scalar move lowering in `scalar_move-1.c`, including the exact `vsetvl*` setup and transfer instruction selection.

## Important APIs/Data Structures
- Key RVV intrinsics used here include `__riscv_vmv_x_s_i32m1_i32`, `__riscv_vmv_x_s_i32mf2_i32`, `__riscv_vadd_vv_i32m1`, `__riscv_vmv_v_x_i32m2`, `__riscv_vmv_x_s_i32m2_i32`.
- Important vector/data types include `size_t`, `vint32m1_t`, `vint32mf2_t`, `vint32m2_t`.
- Named functions defined or exposed by the file are `foo1`, `foo2`, `foo3`, `foo4`, `foo5`.
- The central data structures are the RVV vector typedefs and scalar parameters named in the file; they encode element width, LMUL, and signedness directly in the type system.

## Control Flow
Control flow is intentionally flat: one or more small helper functions perform a single RVV intrinsic sequence and then return or store the result, leaving pass/fail to compile acceptance or DejaGnu post-processing.

## Dependencies
- Includes listed local helper `riscv_vector.h`, so the testcase integrates with another in-scope source artifact.

## Integration Points
- Depends on the public RVV intrinsic API surface in `riscv_vector.h`, tying frontend builtin typing to backend lowering.

## Risks
- Aggressive pointer casts are useful for minimization but depend on backend assumptions about aliasing and object representation.

## Test/Build Signals
- Uses directive `dg-do compile `.
- Uses directive `dg-options "-march=rv32gcv -mabi=ilp32d -fno-schedule-insns -fno-schedule-insns2 -O3" `.
