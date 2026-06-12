# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/intrisinc-vrgatherei16.c

## Purpose
This compile test covers the RVV `vrgatherei16` gather intrinsic family, including masked and unmasked forms on half-precision floating-point vectors.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vrgatherei16_vv_f16mf4`, `__riscv_vrgatherei16_vv_f16m8`, `__riscv_vrgatherei16_vv_f16mf4_m`, `__riscv_vrgatherei16_vv_f16m8_m`. Key vector/data types: `vfloat16mf4_t`, `vuint16mf4_t`, `vfloat16m8_t`, `vuint16m8_t`, `vbool64_t`, `vbool2_t`, `float16_t`. Defined functions: `test_vrgatherei16_vv_f16mf4`, `test_vrgatherei16_vv_f16m8`, `test_vrgatherei16_vv_f16mf4_m`, `test_vrgatherei16_vv_f16m8_m`.

## Control flow
The file defines 4 top-level function(s): `test_vrgatherei16_vv_f16mf4`, `test_vrgatherei16_vv_f16m8`, `test_vrgatherei16_vv_f16mf4_m`, `test_vrgatherei16_vv_f16m8_m`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv_zvfh -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
Instruction-selection drift is the main risk: a rename in the intrinsic headers, a pattern bug in the backend, or an unexpected combine pass could map the intrinsic to the wrong RVV opcode family.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv_zvfh -mabi=lp64 -O3`. Final checks: `scan-assembler-times vrgatherei16.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+ 4`. Assembler/tree expectations mention `vrgatherei16.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+`.
