# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/float-point-frm-insert-1.c

## Purpose
This compile test exercises `_rm` RVV floating-point intrinsics with explicit rounding-mode immediates. Its purpose is to verify that GCC emits the required FRM save/set/restore sequence around each call site.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vfadd_vv_f32m1_rm`, `__riscv_vfadd_vv_f32m1_rm_m`, `__riscv_vfadd_vf_f32m1_rm`, `__riscv_vfadd_vf_f32m1_rm_m`. Key vector/data types: `vfloat32m1_t`, `vbool32_t`, `float32_t`. Defined functions: `test_riscv_vfadd_vv_f32m1_rm`, `test_vfadd_vv_f32m1_rm_m`, `test_vfadd_vf_f32m1_rm`, `test_vfadd_vf_f32m1_rm_m`.

## Control flow
The file defines 4 top-level function(s): `test_riscv_vfadd_vv_f32m1_rm`, `test_vfadd_vv_f32m1_rm_m`, `test_vfadd_vf_f32m1_rm`, `test_vfadd_vf_f32m1_rm_m`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. They are tightly coupled to CSR-management logic for FRM or VXRM, so register allocation, scheduler motion, and instruction-combining passes all influence the final result.

## Risks
CSR-management bugs are a key risk here: missing saves, redundant restores, or leaked rounding mode changes can produce either wrong answers or unnecessary serialization.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Final checks: `scan-assembler-times vfadd\.v[vf]\s+v[0-9]+,\s*v[0-9]+,\s*[fav]+[0-9]+ 4`, `scan-assembler-times fsrm\s+[axs][0-9]+ 4`, `scan-assembler-times frrm\s+[axs][0-9]+ 4`, `scan-assembler-times fsrmi\s+[01234] 4`. Assembler/tree expectations mention `vfadd\.v[vf]\s+v[0-9]+,\s*v[0-9]+,\s*[fav]+[0-9]+`, `fsrm\s+[axs][0-9]+`, `frrm\s+[axs][0-9]+`, `fsrmi\s+[01234]`.
