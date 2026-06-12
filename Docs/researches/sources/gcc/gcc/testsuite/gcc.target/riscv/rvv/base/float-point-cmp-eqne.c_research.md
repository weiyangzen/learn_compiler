# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/float-point-cmp-eqne.c

## Purpose
This compile test covers RVV floating-point compare intrinsics in both vector-vector and vector-scalar forms, including constant operands such as zero, one, and NaN payload constructors.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vmf`, `__riscv_vfmv_s_f_f`, `__riscv_vmor`, `__riscv_vmerge_vvm_f`. Compiler builtins under test: `__builtin_nanf`, `__builtin_nan`. Macro generators: `CMP_FLOAT_VF_1`, `CMP_FLOAT_VF_2`. Macro instantiations drive the coverage matrix via `CMP_FLOAT_VF_1(0, 32, eq, 0.0)`, `CMP_FLOAT_VF_1(1, 32, eq, 1.0)`, `CMP_FLOAT_VF_1(2, 32, eq, __builtin_nanf ("123")`, `CMP_FLOAT_VF_1(3, 32, ne, 0.0)`, `CMP_FLOAT_VF_1(4, 32, ne, 1.0)`, `CMP_FLOAT_VF_1(5, 32, ne, __builtin_nanf ("123")`, and 18 more.

## Control flow
A macro-generated matrix expands the test surface rather than hand-writing each function variant. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
Instruction-selection drift is the main risk: a rename in the intrinsic headers, a pattern bug in the backend, or an unexpected combine pass could map the intrinsic to the wrong RVV opcode family.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Final checks: `scan-assembler-times vmfeq\.vf 12`, `scan-assembler-times vmfne\.vf 12`, `scan-assembler-times vmfeq\.vv 6`, `scan-assembler-times vmfne\.vv 6`. Assembler/tree expectations mention `vmfeq\.vf`, `vmfne\.vf`, `vmfeq\.vv`, `vmfne\.vv`.
