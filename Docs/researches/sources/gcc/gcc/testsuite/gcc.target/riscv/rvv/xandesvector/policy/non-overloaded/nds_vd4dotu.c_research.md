# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xandesvector/policy/non-overloaded/nds_vd4dotu.c

## Purpose
Validates GCC's Andes custom RVV intrinsic surface by compiling thin wrappers around `__riscv_nds_vd4dotu_vv_u32mf2_tu` across multiple LMUL, mask, tail-policy, and rounding-mode variants, then matching the expected custom instruction in the final assembly.

## Important APIs/data structures
- Functions/wrappers: test_nds_vd4dotu_vv_u32mf2_tu, test_nds_vd4dotu_vv_u32m1_tu, test_nds_vd4dotu_vv_u32m2_tu, test_nds_vd4dotu_vv_u32m4_tu, test_nds_vd4dotu_vv_u32m8_tu, test_nds_vd4dotu_vv_u64m1_tu, test_nds_vd4dotu_vv_u64m2_tu, test_nds_vd4dotu_vv_u64m4_tu, test_nds_vd4dotu_vv_u64m8_tu, test_nds_vd4dotu_vv_u32mf2_tum, test_nds_vd4dotu_vv_u32m1_tum, test_nds_vd4dotu_vv_u32m2_tum, and 24 more.
- Intrinsics/builtins: __riscv_nds_vd4dotu_vv_u32mf2_tu, __riscv_nds_vd4dotu_vv_u32m1_tu, __riscv_nds_vd4dotu_vv_u32m2_tu, __riscv_nds_vd4dotu_vv_u32m4_tu, __riscv_nds_vd4dotu_vv_u32m8_tu, __riscv_nds_vd4dotu_vv_u64m1_tu, __riscv_nds_vd4dotu_vv_u64m2_tu, __riscv_nds_vd4dotu_vv_u64m4_tu, __riscv_nds_vd4dotu_vv_u64m8_tu, __riscv_nds_vd4dotu_vv_u32mf2_tum, __riscv_nds_vd4dotu_vv_u32m1_tum, __riscv_nds_vd4dotu_vv_u32m2_tum, and 24 more.
- Vector and mask types: vuint32mf2_t, vuint8mf2_t, vuint32m1_t, vuint8m1_t, vuint32m2_t, vuint8m2_t, vuint32m4_t, vuint8m4_t, vuint32m8_t, vuint8m8_t, vuint64m1_t, vuint16m1_t, and 11 more.

## Control flow
Top-level entry points are test_nds_vd4dotu_vv_u32mf2_tu, test_nds_vd4dotu_vv_u32m1_tu, test_nds_vd4dotu_vv_u32m2_tu, test_nds_vd4dotu_vv_u32m4_tu, test_nds_vd4dotu_vv_u32m8_tu, test_nds_vd4dotu_vv_u64m1_tu, test_nds_vd4dotu_vv_u64m2_tu, test_nds_vd4dotu_vv_u64m4_tu, test_nds_vd4dotu_vv_u64m8_tu, test_nds_vd4dotu_vv_u32mf2_tum, and 26 more. Each wrapper is straight-line: it forwards arguments directly to one Andes intrinsic variant and returns the result, so the only meaningful flow is the compile-time expansion across overload and policy forms.

## Dependencies
Direct includes: "andes_vector.h". Build options require RISC-V targets/features such as rv32gv_xandesvdot, ilp32, rv64gv_xandesvdot, lp64d. The Andes tests depend on backend support for the advertised extension (`xandesvdot`, `xandesvpackfph`, `xandesvbfhcvt`, or `xandesvsintload`) plus the wrapped `andes_vector.h` declarations.

## Integration points
This file integrates the frontend intrinsic declarations with the RISC-V backend's pattern selection by demanding that the final assembly contain the named Andes opcode. Key compiler-facing entry points are __riscv_nds_vd4dotu_vv_u32mf2_tu, __riscv_nds_vd4dotu_vv_u32m1_tu, __riscv_nds_vd4dotu_vv_u32m2_tu, __riscv_nds_vd4dotu_vv_u32m4_tu, __riscv_nds_vd4dotu_vv_u32m8_tu, __riscv_nds_vd4dotu_vv_u64m1_tu, __riscv_nds_vd4dotu_vv_u64m2_tu, __riscv_nds_vd4dotu_vv_u64m4_tu, and 28 more, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 1 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. Coverage is compile-only and wrapper-based, so it will not catch runtime semantic issues in the custom operation beyond whether GCC accepts the intrinsic and emits the expected opcode.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-march=rv32gv_xandesvdot -O3 -mabi=ilp32" { target { rv32 } } } */, /* { dg-options "-march=rv64gv_xandesvdot -O3 -mabi=lp64d" { target { rv64 } } } */, /* { dg-final { scan-assembler-times {vseti?vli\s+[a-z0-9]+,\s*[a-z0-9]+,\s*e[0-9]+,\s*mf?[1248],\s*t[au],\s*m[au]\s+nds\.vd4dotu[ivxfswum.]*\s+} 36 } } */. Compilation is driven by options such as -march=rv32gv_xandesvdot -O3 -mabi=ilp32, -march=rv64gv_xandesvdot -O3 -mabi=lp64d. Post-build validation uses 1 scan directive(s) to match assembler or RTL dump output.
