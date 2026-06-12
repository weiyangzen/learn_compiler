# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/integer-cmp-eqne.c

## Purpose
This compile test covers integer equality and inequality compare intrinsics for RVV vector and scalar operands, including immediate-friendly constant cases.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vms`. Macro generators: `CMP_VF_1`, `CMP_VF_2`. Macro instantiations drive the coverage matrix via `CMP_VF_1(0, 8, eq)`, `CMP_VF_1(1, 16, eq)`, `CMP_VF_1(2, 32, eq)`, `CMP_VF_1(3, 64, eq)`, `CMP_VF_1(0, 8, ne)`, `CMP_VF_1(1, 16, ne)`, and 34 more.

## Control flow
A macro-generated matrix expands the test surface rather than hand-writing each function variant. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
Canonicalization regressions are a risk: shortcut identities and literal-zero handling can start emitting larger or less stable instruction sequences if simplification rules change.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Final checks: `scan-assembler-times vmseq\.vx 12`, `scan-assembler-times vmsne\.vx 12`, `scan-assembler-times vmseq\.vi 8`, `scan-assembler-times vmsne\.vi 8`. Assembler/tree expectations mention `vmseq\.vx`, `vmsne\.vx`, `vmseq\.vi`, `vmsne\.vi`.
