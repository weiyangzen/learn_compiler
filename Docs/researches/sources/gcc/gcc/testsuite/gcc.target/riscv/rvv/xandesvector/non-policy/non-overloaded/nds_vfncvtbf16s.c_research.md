# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xandesvector/non-policy/non-overloaded/nds_vfncvtbf16s.c

## Purpose
Validates GCC's Andes custom RVV intrinsic surface by compiling thin wrappers around `__riscv_nds_vfncvt_bf16_s_bf16mf4` across multiple LMUL, mask, tail-policy, and rounding-mode variants, then matching the expected custom instruction in the final assembly.

## Important APIs/data structures
- Functions/wrappers: test_nds_vfncvt_bf16_s_bf16mf4, test_nds_vfncvt_bf16_s_bf16mf2, test_nds_vfncvt_bf16_s_bf16m1, test_nds_vfncvt_bf16_s_bf16m2, test_nds_vfncvt_bf16_s_bf16m4, test_nds_vfncvt_bf16_s_bf16mf4_rm, test_nds_vfncvt_bf16_s_bf16mf2_rm, test_nds_vfncvt_bf16_s_bf16m1_rm, test_nds_vfncvt_bf16_s_bf16m2_rm, test_nds_vfncvt_bf16_s_bf16m4_rm.
- Intrinsics/builtins: __riscv_nds_vfncvt_bf16_s_bf16mf4, __riscv_nds_vfncvt_bf16_s_bf16mf2, __riscv_nds_vfncvt_bf16_s_bf16m1, __riscv_nds_vfncvt_bf16_s_bf16m2, __riscv_nds_vfncvt_bf16_s_bf16m4, __riscv_nds_vfncvt_bf16_s_bf16mf4_rm, __riscv_nds_vfncvt_bf16_s_bf16mf2_rm, __riscv_nds_vfncvt_bf16_s_bf16m1_rm, __riscv_nds_vfncvt_bf16_s_bf16m2_rm, __riscv_nds_vfncvt_bf16_s_bf16m4_rm.
- Vector and mask types: vbfloat16mf4_t, vfloat32mf2_t, vbfloat16mf2_t, vfloat32m1_t, vbfloat16m1_t, vfloat32m2_t, vbfloat16m2_t, vfloat32m4_t, vbfloat16m4_t, vfloat32m8_t.

## Control flow
Top-level entry points are test_nds_vfncvt_bf16_s_bf16mf4, test_nds_vfncvt_bf16_s_bf16mf2, test_nds_vfncvt_bf16_s_bf16m1, test_nds_vfncvt_bf16_s_bf16m2, test_nds_vfncvt_bf16_s_bf16m4, test_nds_vfncvt_bf16_s_bf16mf4_rm, test_nds_vfncvt_bf16_s_bf16mf2_rm, test_nds_vfncvt_bf16_s_bf16m1_rm, test_nds_vfncvt_bf16_s_bf16m2_rm, test_nds_vfncvt_bf16_s_bf16m4_rm. Each wrapper is straight-line: it forwards arguments directly to one Andes intrinsic variant and returns the result, so the only meaningful flow is the compile-time expansion across overload and policy forms.

## Dependencies
Direct includes: "andes_vector.h". Build options require RISC-V targets/features such as rv32gv_xandesvbfhcvt, ilp32, rv64gv_xandesvbfhcvt, lp64d. The Andes tests depend on backend support for the advertised extension (`xandesvdot`, `xandesvpackfph`, `xandesvbfhcvt`, or `xandesvsintload`) plus the wrapped `andes_vector.h` declarations.

## Integration points
This file integrates the frontend intrinsic declarations with the RISC-V backend's pattern selection by demanding that the final assembly contain the named Andes opcode. Key compiler-facing entry points are __riscv_nds_vfncvt_bf16_s_bf16mf4, __riscv_nds_vfncvt_bf16_s_bf16mf2, __riscv_nds_vfncvt_bf16_s_bf16m1, __riscv_nds_vfncvt_bf16_s_bf16m2, __riscv_nds_vfncvt_bf16_s_bf16m4, __riscv_nds_vfncvt_bf16_s_bf16mf4_rm, __riscv_nds_vfncvt_bf16_s_bf16mf2_rm, __riscv_nds_vfncvt_bf16_s_bf16m1_rm, and 2 more, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 1 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. Coverage is compile-only and wrapper-based, so it will not catch runtime semantic issues in the custom operation beyond whether GCC accepts the intrinsic and emits the expected opcode.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-march=rv32gv_xandesvbfhcvt -mabi=ilp32 -O3 -fno-schedule-insns -fno-schedule-insns2" { target { rv32 } } } */, /* { dg-options "-march=rv64gv_xandesvbfhcvt -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2" { target { rv64 } } } */, /* { dg-final { scan-assembler-times {vseti?vli\s+[a-z0-9]+,\s*a0,\s*e[0-9]+,\s*mf?[1248],\s*t[au],\s*m[au]\s+vmv[1248]r\.v\s+[0-9v,]+\s+nds\.vfncvt\.bf16\.s[ivxfswum.]*\s+} 10 } } */. Compilation is driven by options such as -march=rv32gv_xandesvbfhcvt -mabi=ilp32 -O3 -fno-schedule-insns -fno-schedule-insns2, -march=rv64gv_xandesvbfhcvt -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2. Post-build validation uses 1 scan directive(s) to match assembler or RTL dump output.
