# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vsetvl_bug-3.c

## Purpose
Captures a regression case for RVV vsetvl insertion. The source is small but intentionally shaped to preserve a previously failing CFG, loop, or optimization interaction in the testsuite.

## Important APIs/data structures
- Functions/wrappers: foo.
- Intrinsics/builtins: __riscv_vsetvl_e64m1, __riscv_vle64_v_u64m1, __riscv_vslide1down_vx_u64m1, __riscv_vse64_v_u64m1.
- Vector and mask types: uint64_t, vuint64m1_t.

## Control flow
Top-level entry points are foo. Intrinsic or builtin calls appear as __riscv_vsetvl_e64m1, __riscv_vle64_v_u64m1, __riscv_vslide1down_vx_u64m1, __riscv_vse64_v_u64m1, and the tests rely on GCC lowering them into specific `vsetvli` plus vector op sequences.

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as rv32gcv, ilp32d. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Key compiler-facing entry points are __riscv_vsetvl_e64m1, __riscv_vle64_v_u64m1, __riscv_vslide1down_vx_u64m1, __riscv_vse64_v_u64m1, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 1 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. These files are tightly coupled to current `insert-vsetvl` heuristics; changes to CFG cleanup, loop unrolling, or tail-policy defaults can shift the expected `vsetvli` count.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-march=rv32gcv -mabi=ilp32d -O2 -fdump-rtl-vsetvl-details" } */, /* { dg-final { scan-rtl-dump-not "Eliminate insn" "vsetvl" } } */. Compilation is driven by options such as -march=rv32gcv -mabi=ilp32d -O2 -fdump-rtl-vsetvl-details. Post-build validation uses 1 scan directive(s) to match assembler or RTL dump output.
