# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xandesvector/non-policy/non-overloaded/nds_vln8.c

## Purpose
Validates GCC's Andes custom RVV intrinsic surface by compiling thin wrappers around `__riscv_nds_vln8_v_i8mf8` across multiple LMUL, mask, tail-policy, and rounding-mode variants, then matching the expected custom instruction in the final assembly.

## Important APIs/data structures
- Functions/wrappers: test_vln8_v_i8mf8, test_vln8_v_i8mf4, test_vln8_v_i8mf2, test_vln8_v_i8m1, test_vln8_v_i8m2, test_vln8_v_i8m4, test_vln8_v_i8m8, test_vln8_v_i8mf8_m, test_vln8_v_i8mf4_m, test_vln8_v_i8mf2_m, test_vln8_v_i8m1_m, test_vln8_v_i8m2_m, and 2 more.
- Intrinsics/builtins: __riscv_nds_vln8_v_i8mf8, __riscv_nds_vln8_v_i8mf4, __riscv_nds_vln8_v_i8mf2, __riscv_nds_vln8_v_i8m1, __riscv_nds_vln8_v_i8m2, __riscv_nds_vln8_v_i8m4, __riscv_nds_vln8_v_i8m8, __riscv_nds_vln8_v_i8mf8_m, __riscv_nds_vln8_v_i8mf4_m, __riscv_nds_vln8_v_i8mf2_m, __riscv_nds_vln8_v_i8m1_m, __riscv_nds_vln8_v_i8m2_m, and 2 more.
- Vector and mask types: vint8mf8_t, vint8mf4_t, vint8mf2_t, vint8m1_t, vint8m2_t, vint8m4_t, vint8m8_t, vbool64_t, vbool32_t, vbool16_t, vbool8_t, vbool4_t, and 2 more.

## Control flow
Top-level entry points are test_vln8_v_i8mf8, test_vln8_v_i8mf4, test_vln8_v_i8mf2, test_vln8_v_i8m1, test_vln8_v_i8m2, test_vln8_v_i8m4, test_vln8_v_i8m8, test_vln8_v_i8mf8_m, test_vln8_v_i8mf4_m, test_vln8_v_i8mf2_m, and 4 more. Each wrapper is straight-line: it forwards arguments directly to one Andes intrinsic variant and returns the result, so the only meaningful flow is the compile-time expansion across overload and policy forms.

## Dependencies
Direct includes: "andes_vector.h". Build options require RISC-V targets/features such as rv32gv_xandesvsintload, ilp32, rv64gv_xandesvsintload, lp64d. The Andes tests depend on backend support for the advertised extension (`xandesvdot`, `xandesvpackfph`, `xandesvbfhcvt`, or `xandesvsintload`) plus the wrapped `andes_vector.h` declarations.

## Integration points
This file integrates the frontend intrinsic declarations with the RISC-V backend's pattern selection by demanding that the final assembly contain the named Andes opcode. Key compiler-facing entry points are __riscv_nds_vln8_v_i8mf8, __riscv_nds_vln8_v_i8mf4, __riscv_nds_vln8_v_i8mf2, __riscv_nds_vln8_v_i8m1, __riscv_nds_vln8_v_i8m2, __riscv_nds_vln8_v_i8m4, __riscv_nds_vln8_v_i8m8, __riscv_nds_vln8_v_i8mf8_m, and 6 more, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 1 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. Coverage is compile-only and wrapper-based, so it will not catch runtime semantic issues in the custom operation beyond whether GCC accepts the intrinsic and emits the expected opcode.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-march=rv32gv_xandesvsintload -O3 -mabi=ilp32" { target { rv32 } } } */, /* { dg-options "-march=rv64gv_xandesvsintload -O3 -mabi=lp64d" { target { rv64 } } } */, /* { dg-final { scan-assembler-times {vseti?vli\s+[a-z0-9]+,\s*[a-z0-9]+,\s*e[0-9]+,\s*mf?[1248],\s*t[au],\s*m[au]\s+nds\.vln8\.v\s+} 14 } } */. Compilation is driven by options such as -march=rv32gv_xandesvsintload -O3 -mabi=ilp32, -march=rv64gv_xandesvsintload -O3 -mabi=lp64d. Post-build validation uses 1 scan directive(s) to match assembler or RTL dump output.
