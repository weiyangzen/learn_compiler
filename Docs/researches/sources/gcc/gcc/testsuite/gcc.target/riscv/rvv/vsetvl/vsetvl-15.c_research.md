# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vsetvl-15.c

## Purpose
Exercises explicit RVV configuration builtins such as `__riscv_vsetvl_*` inside loops or helper functions. The test verifies how many `vsetvli` instructions survive after GCC hoists, merges, or reuses vector setup.

## Important APIs/data structures
- Functions/wrappers: foo.
- Intrinsics/builtins: __riscv_vsetvl_e32m1, __riscv_vsetvl_e16mf2, __riscv_vle32_v_i32m1, __riscv_vle32_v_i32m1_tu, __riscv_vse32_v_i32m1.
- Vector and mask types: int32_t, vint32m1_t.

## Control flow
Top-level entry points are foo. The file contains 1 loop construct(s), which is the main place where vector configuration reuse or reinsertion is exercised. Control reaches vector code through 1 `if`/`else` decision point(s). Intrinsic or builtin calls appear as __riscv_vsetvl_e32m1, __riscv_vsetvl_e16mf2, __riscv_vle32_v_i32m1, __riscv_vle32_v_i32m1_tu, __riscv_vse32_v_i32m1, and the tests rely on GCC lowering them into specific `vsetvli` plus vector op sequences.

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as scalable, rv32gcv, ilp32. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Key compiler-facing entry points are __riscv_vsetvl_e32m1, __riscv_vsetvl_e16mf2, __riscv_vle32_v_i32m1, __riscv_vle32_v_i32m1_tu, __riscv_vse32_v_i32m1, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 2 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. These files are tightly coupled to current `insert-vsetvl` heuristics; changes to CFG cleanup, loop unrolling, or tail-policy defaults can shift the expected `vsetvli` count.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2" } */, /* { dg-final { scan-assembler-times {vsetvli} 2 { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-g" no-opts "-funroll-loops" } } } } */, /* { dg-final { scan-assembler-times {srli\s+[a-x0-9]+,\s*[a-x0-9]+,\s*4} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } } } } */. Compilation is driven by options such as -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2. Post-build validation uses 2 scan directive(s) to match assembler or RTL dump output.
