# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vsetvlmax-6.c

## Purpose
Tests explicit `__riscv_vsetvlmax_*` usage and the code generated around full-VLMAX loads, stores, or tail-undisturbed chains. The file checks that GCC emits the expected `vsetvli` form and folds repeated max-length setup when the vtype stays constant.

## Important APIs/data structures
- Functions/wrappers: foo.
- Intrinsics/builtins: __riscv_vle32_v_i32m1, __riscv_vsetvlmax_e16mf2, __riscv_vle32_v_i32m1_tu, __riscv_vse32_v_i32m1, __riscv_vle8_v_i8mf2, __riscv_vsetvlmax_e8mf2, __riscv_vle8_v_i8mf2_tu, __riscv_vse8_v_i8mf2.
- Vector and mask types: vint32m1_t, vint8mf2_t.

## Control flow
Top-level entry points are foo. The file contains 1 loop construct(s), which is the main place where vector configuration reuse or reinsertion is exercised. Intrinsic or builtin calls appear as __riscv_vle32_v_i32m1, __riscv_vsetvlmax_e16mf2, __riscv_vle32_v_i32m1_tu, __riscv_vse32_v_i32m1, __riscv_vle8_v_i8mf2, __riscv_vsetvlmax_e8mf2, __riscv_vle8_v_i8mf2_tu, __riscv_vse8_v_i8mf2, and the tests rely on GCC lowering them into specific `vsetvli` plus vector op sequences.

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as scalable, rv32gcv, ilp32. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Key compiler-facing entry points are __riscv_vle32_v_i32m1, __riscv_vsetvlmax_e16mf2, __riscv_vle32_v_i32m1_tu, __riscv_vse32_v_i32m1, __riscv_vle8_v_i8mf2, __riscv_vsetvlmax_e8mf2, __riscv_vle8_v_i8mf2_tu, __riscv_vse8_v_i8mf2, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 3 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. These files are tightly coupled to current `insert-vsetvl` heuristics; changes to CFG cleanup, loop unrolling, or tail-policy defaults can shift the expected `vsetvli` count.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2" } */, /* { dg-final { scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e32,\s*m1,\s*tu,\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } } } } */, /* { dg-final { scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf2,\s*tu,\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } } } } */, and 1 more. Compilation is driven by options such as -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2. Post-build validation uses 3 scan directive(s) to match assembler or RTL dump output.
