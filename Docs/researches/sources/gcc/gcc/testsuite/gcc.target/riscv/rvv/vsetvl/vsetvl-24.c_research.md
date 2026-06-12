# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vsetvl-24.c

## Purpose
Exercises explicit RVV configuration builtins such as `__riscv_vsetvl_*` inside loops or helper functions. The test verifies how many `vsetvli` instructions survive after GCC hoists, merges, or reuses vector setup.

## Important APIs/data structures
- Functions/wrappers: foo.
- Intrinsics/builtins: __riscv_vsetvlmax_e8m1.

## Control flow
Top-level entry points are foo. Intrinsic or builtin calls appear as __riscv_vsetvlmax_e8m1, and the tests rely on GCC lowering them into specific `vsetvli` plus vector op sequences.

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as scalable, rv64gcv, lp64d. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Key compiler-facing entry points are __riscv_vsetvlmax_e8m1, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 1 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. These files are tightly coupled to current `insert-vsetvl` heuristics; changes to CFG cleanup, loop unrolling, or tail-policy defaults can shift the expected `vsetvli` count.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-mrvv-vector-bits=scalable -march=rv64gcv -mabi=lp64d" } */, /* { dg-final { scan-assembler-times {\tvsetvli\t[a-x0-9]+,zero,e8,m1,ta,ma} 1 } } */. Compilation is driven by options such as -mrvv-vector-bits=scalable -march=rv64gcv -mabi=lp64d. Post-build validation uses 1 scan directive(s) to match assembler or RTL dump output.
