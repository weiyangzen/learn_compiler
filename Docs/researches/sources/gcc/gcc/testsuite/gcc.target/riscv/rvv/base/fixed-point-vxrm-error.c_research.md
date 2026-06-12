# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/fixed-point-vxrm-error.c

## Purpose
This diagnostic test validates the intrinsic prototypes for fixed-point RVV operations whose API surface differs depending on whether an explicit `vxrm` rounding-mode argument is required.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vsadd_vv_i8mf8`, `__riscv_vsaddu_vv_u8mf8`, `__riscv_vssub_vv_i8mf8`, `__riscv_vssubu_vv_u8mf8`. Key vector/data types: `vint8mf8_t`, `vuint8mf8_t`. Defined functions: `test_vsadd_vv_i8mf8`, `test_vsaddu_vv_u8mf8`, `test_vssub_vv_i8mf8`, `test_vssubu_vv_u8mf8`.

## Control flow
The file defines 4 top-level function(s): `test_vsadd_vv_i8mf8`, `test_vsaddu_vv_u8mf8`, `test_vssub_vv_i8mf8`, `test_vssubu_vv_u8mf8`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. They are tightly coupled to CSR-management logic for FRM or VXRM, so register allocation, scheduler motion, and instruction-combining passes all influence the final result.

## Risks
CSR-management bugs are a key risk here: missing saves, redundant restores, or leaked rounding mode changes can produce either wrong answers or unnecessary serialization.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Expected diagnostics: `too many arguments to function '__riscv_vsadd_vv_i8mf8'`, `too many arguments to function '__riscv_vsaddu_vv_u8mf8'`, `too many arguments to function '__riscv_vssub_vv_i8mf8'`, `too many arguments to function '__riscv_vssubu_vv_u8mf8'`.
