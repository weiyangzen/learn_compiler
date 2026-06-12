# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/float-point-frm-run-1.c

## Purpose
This runtime test checks observable FRM behavior, not just code shape. It uses helper routines that read and write the scalar FRM CSR to verify that RVV `_rm` intrinsics leave the architectural state expected by the ABI and intrinsic contract.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vfadd_vv_f32m1_rm`. Key vector/data types: `vfloat32m1_t`. Defined functions: `DEFINE_TEST_FUNC`. Macro generators: `DEFINE_TEST_FUNC`, `RUN_TEST_FUNC`. Macro instantiations drive the coverage matrix via `DEFINE_TEST_FUNC(0)`, `DEFINE_TEST_FUNC(1)`, `DEFINE_TEST_FUNC(2)`, `DEFINE_TEST_FUNC(3)`, `DEFINE_TEST_FUNC(4)`, `RUN_TEST_FUNC(0, op1, op2, vl)`, and 4 more.

## Control flow
The file defines 1 top-level function(s): `DEFINE_TEST_FUNC`. A macro-generated matrix expands the test surface rather than hand-writing each function variant. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated. A `main` function drives end-to-end execution, initializes sample values, and aborts on observable mismatches.

## Dependencies
Headers: `"riscv_vector.h"`, `<stdio.h>`, `<stdint-gcc.h>`, `"float-point-frm-run.h"`. Build options pin the target configuration to `-O3`. The DejaGnu action is `run target riscv_v`. It also depends on the local FRM helper header for CSR read/write and assertion utilities.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. They are tightly coupled to CSR-management logic for FRM or VXRM, so register allocation, scheduler motion, and instruction-combining passes all influence the final result. Runtime cases additionally depend on simulator or hardware execution for the selected RVV target, so they validate observable behavior rather than only assembler text.

## Risks
CSR-management bugs are a key risk here: missing saves, redundant restores, or leaked rounding mode changes can produce either wrong answers or unnecessary serialization.

## Test/build signals
Mode: `run target riscv_v`. Command-line options: `-O3`.
