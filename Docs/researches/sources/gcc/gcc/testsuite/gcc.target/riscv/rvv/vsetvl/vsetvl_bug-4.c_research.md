# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vsetvl_bug-4.c

## Purpose
Captures a regression case for RVV vsetvl insertion. The source is small but intentionally shaped to preserve a previously failing CFG, loop, or optimization interaction in the testsuite.

## Important APIs/data structures
- Functions/wrappers: foo.
- Intrinsics/builtins: __riscv_vmv_x_s_u16m1_u16, __riscv_vsetvl_e8mf2, __riscv_vadd_vx_u16m1, __riscv_vadd_vv_u16m1.
- Vector and mask types: vuint16m1_t, uint16_t.

## Control flow
Top-level entry points are foo. Intrinsic or builtin calls appear as __riscv_vmv_x_s_u16m1_u16, __riscv_vsetvl_e8mf2, __riscv_vadd_vx_u16m1, __riscv_vadd_vv_u16m1, and the tests rely on GCC lowering them into specific `vsetvli` plus vector op sequences.

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as rv64gcv, lp64d. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Key compiler-facing entry points are __riscv_vmv_x_s_u16m1_u16, __riscv_vsetvl_e8mf2, __riscv_vadd_vx_u16m1, __riscv_vadd_vv_u16m1, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 2 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. These files are tightly coupled to current `insert-vsetvl` heuristics; changes to CFG cleanup, loop unrolling, or tail-policy defaults can shift the expected `vsetvli` count.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-march=rv64gcv -mabi=lp64d -O2 -fno-schedule-insns -fdump-rtl-vsetvl-details" } */, /* { dg-final { scan-rtl-dump "Eliminate insn" "vsetvl" } } */, /* { dg-final { scan-assembler-times {vsetvli} 2 } } */. Compilation is driven by options such as -march=rv64gcv -mabi=lp64d -O2 -fno-schedule-insns -fdump-rtl-vsetvl-details. Post-build validation uses 2 scan directive(s) to match assembler or RTL dump output.
