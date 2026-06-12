# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/dup-1.c

## Purpose
This GIMPLE-oriented duplication test checks how literal zero vectors or masks are materialized for many RVV types. It exists to keep GCC's vector duplicate lowering canonical across the full type lattice.

## Important APIs/data structures
Key vector/data types: `vint8mf8_t`, `vint8mf4_t`, `vint8mf2_t`, `vint8m1_t`, `vint8m2_t`, `vint8m4_t`, `vint8m8_t`, `vuint8mf8_t`, `vuint8mf4_t`, `vuint8mf2_t`, `vuint8m1_t`, `vuint8m2_t`, and 40 more. Defined functions: `__GIMPLE`. The file still depends on `riscv_vector.h` types/macros even when the test body is mostly structural.

## Control flow
The file defines 1 top-level function(s): `__GIMPLE`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated. Because the source is written in GIMPLE form, the control flow also validates GCC's GIMPLE parser and later lowering stages instead of only front-end C parsing.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv32gcv -mabi=ilp32 -O3 -fgimple`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. Because the input is GIMPLE, the integration point reaches beyond normal C parsing and into GCC's lower-level testing pipeline.

## Risks
Canonicalization regressions are a risk: shortcut identities and literal-zero handling can start emitting larger or less stable instruction sequences if simplification rules change.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv32gcv -mabi=ilp32 -O3 -fgimple`. Final checks: `scan-assembler-times vmv\.v\.i\s+(?:v[0-9]|v[1-2][0-9]|v3[0-1]),\s*0 52`. Assembler/tree expectations mention `vmv\.v\.i\s+(?:v[0-9]|v[1-2][0-9]|v3[0-1]),\s*0`.
