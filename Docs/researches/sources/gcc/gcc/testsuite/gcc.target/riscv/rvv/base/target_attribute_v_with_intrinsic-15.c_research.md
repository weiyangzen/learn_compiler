# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/target_attribute_v_with_intrinsic-15.c

## Purpose
Checks that per-function `target("arch=...")` attributes in `target_attribute_v_with_intrinsic-15.c` enable or constrain the RVV intrinsic surface expected by the testcase.

## Important APIs/Data Structures
- Key RVV intrinsics used here include `__riscv_vadd_vv_i8m1`, `__riscv_vadd_vv_i16m1`, `__riscv_vadd_vv_i32m1`, `__riscv_vadd_vv_i64m1`, `__riscv_vfadd_vv_f32m1`, `__riscv_vfadd_vv_f64m1`.
- Important vector/data types include `vint8m1_t`, `size_t`, `vint16m1_t`, `vint32m1_t`, `vint64m1_t`, `vfloat32m1_t`, `vfloat64m1_t`.
- Named functions defined or exposed by the file are `__attribute__`.
- Per-function target attributes are part of the contract because they determine which RVV types and builtins are legal in each body.

## Control Flow
Control flow is intentionally flat: one or more small helper functions perform a single RVV intrinsic sequence and then return or store the result, leaving pass/fail to compile acceptance or DejaGnu post-processing.

## Dependencies
- Includes listed local helper `riscv_vector.h`, so the testcase integrates with another in-scope source artifact.

## Integration Points
- Depends on the public RVV intrinsic API surface in `riscv_vector.h`, tying frontend builtin typing to backend lowering.

## Risks
- The test is tightly coupled to RVV extension gating rules and may need updates when GCC changes how `-march`, `target` attributes, or `-mrvv-vector-bits` interact.

## Test/Build Signals
- Uses directive `dg-do compile `.
- Uses directive `dg-options "-march=rv64gc -mabi=lp64d -O3" `.
