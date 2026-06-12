# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/float-point-nmsub.c

## Purpose
This compile test covers fused RVV floating-point multiply-add and multiply-subtract families, including negated accumulator variants that often differ only by opcode selection.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vfnmsub_vv_f32m1_rm`, `__riscv_vfnmsub_vv_f32m1_rm_m`, `__riscv_vfnmsub_vf_f32m1_rm`, `__riscv_vfnmsub_vf_f32m1_rm_m`, `__riscv_vfnmsub_vv_f32m1`, `__riscv_vfnmsub_vv_f32m1_m`. Key vector/data types: `vfloat32m1_t`, `vbool32_t`, `float32_t`. Defined functions: `test_riscv_vfnmsub_vv_f32m1_rm`, `test_vfnmsub_vv_f32m1_rm_m`, `test_vfnmsub_vf_f32m1_rm`, `test_vfnmsub_vf_f32m1_rm_m`, `test_riscv_vfnmsub_vv_f32m1`, `test_vfnmsub_vv_f32m1_m`.

## Control flow
The file defines 6 top-level function(s): `test_riscv_vfnmsub_vv_f32m1_rm`, `test_vfnmsub_vv_f32m1_rm_m`, `test_vfnmsub_vf_f32m1_rm`, `test_vfnmsub_vf_f32m1_rm_m`, `test_riscv_vfnmsub_vv_f32m1`, `test_vfnmsub_vv_f32m1_m`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
Instruction-selection drift is the main risk: a rename in the intrinsic headers, a pattern bug in the backend, or an unexpected combine pass could map the intrinsic to the wrong RVV opcode family.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Final checks: `scan-assembler-times vfnmsub\.v[vf]\s+v[0-9]+,\s*[fav]+[0-9]+,\s*v[0-9]+ 6`, `scan-assembler-times frrm\s+[axs][0-9]+ 4`, `scan-assembler-times fsrm\s+[axs][0-9]+ 4`, `scan-assembler-times fsrmi\s+[01234] 4`. Assembler/tree expectations mention `vfnmsub\.v[vf]\s+v[0-9]+,\s*[fav]+[0-9]+,\s*v[0-9]+`, `frrm\s+[axs][0-9]+`, `fsrm\s+[axs][0-9]+`, `fsrmi\s+[01234]`.
