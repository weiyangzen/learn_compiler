# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/float-point-dynamic-frm-75.c

## Purpose
This compile test focuses on dynamic floating-point rounding-mode handling for RVV operations. It checks whether GCC inserts, reuses, or suppresses `frrm`, `fsrm`, and `fsrmi` around vector FP instructions according to the intrinsic mix in this file.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vfadd_vv_f32m1_rm`, `__riscv_vfadd_vv_f32m1`. Key vector/data types: `vfloat32m1_t`. Defined functions: `test_float_point_dynamic_frm`.

## Control flow
The file defines 1 top-level function(s): `test_float_point_dynamic_frm`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated. The file also contains 1 conditional check(s), typically for runtime validation or abort-on-mismatch behavior. Inline assembly is used as a barrier or CSR access hook, which prevents undesired optimization and makes architectural state observable.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. They are tightly coupled to CSR-management logic for FRM or VXRM, so register allocation, scheduler motion, and instruction-combining passes all influence the final result.

## Risks
CSR-management bugs are a key risk here: missing saves, redundant restores, or leaked rounding mode changes can produce either wrong answers or unnecessary serialization.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Final checks: `scan-assembler-times vfadd\.v[vf]\s+v[0-9]+,\s*v[0-9]+,\s*[fav]+[0-9]+ 2`, `scan-assembler-times frrm\s+[axs][0-9]+ 1`, `scan-assembler-times fsrm\s+[axs][0-9]+ 1`, `scan-assembler-times fsrmi\s+[01234] 1`, `scan-assembler-not fsrmi\s+[axs][0-9]+,\s*[01234]`. Assembler/tree expectations mention `vfadd\.v[vf]\s+v[0-9]+,\s*v[0-9]+,\s*[fav]+[0-9]+`, `frrm\s+[axs][0-9]+`, `fsrm\s+[axs][0-9]+`, `fsrmi\s+[01234]`, `fsrmi\s+[axs][0-9]+,\s*[01234]`.
