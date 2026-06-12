# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vsetvl_int.c

## Purpose
Verifies that the scalar result of `__riscv_vsetvl_e8mf8` has the expected integer width and sign behavior when passed through 32-bit scalar call/return boundaries on RV64.

## Important APIs/data structures
- Functions/wrappers: foo1, foo2, foo3.
- Intrinsics/builtins: __riscv_vsetvl_e8mf8.
- Vector and mask types: int32_t, uint32_t.

## Control flow
Top-level entry points are foo1, foo2, foo3. Intrinsic or builtin calls appear as __riscv_vsetvl_e8mf8, and the tests rely on GCC lowering them into specific `vsetvli` plus vector op sequences.

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as scalable, rv64gcv, lp64d. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Key compiler-facing entry points are __riscv_vsetvl_e8mf8, which are expected to lower into a stable vector configuration plus the surrounding load/store or arithmetic sequence. Integration with the testsuite harness is encoded through 1 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-mrvv-vector-bits=scalable -march=rv64gcv -mabi=lp64d" } */, /* { dg-final { scan-assembler-not {sext\.w} { target { no-opts "-O0" "-g" } } } } */. Compilation is driven by options such as -mrvv-vector-bits=scalable -march=rv64gcv -mabi=lp64d. Post-build validation uses 1 scan directive(s) to match assembler or RTL dump output.
