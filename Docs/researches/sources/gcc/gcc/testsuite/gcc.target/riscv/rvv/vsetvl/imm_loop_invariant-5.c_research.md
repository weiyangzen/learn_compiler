# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/imm_loop_invariant-5.c

## Purpose
This `imm_loop_invariant` case verifies that immediate AVL configurations can be hoisted or reused as loop-invariant state when the vector mode is stable. The loops are a vehicle for observing whether `vsetivli` stays outside hot paths or is emitted only where needed. In this file, the exercised entry points are `f7`, `f8`, `f9`, `f10`, `f11`, `f12`, `f13`, `f14`. The body drives the pass through vector loads, vector stores, with 16 distinct intrinsic spellings visible in the source.

## Important APIs/Data Structures
The callable surface in the file is `f7(void * restrict in, void * restrict out, int l, int n, int m)`, `f8(void * restrict in, void * restrict out, int l, int n, int m)`, `f9(void * restrict in, void * restrict out, int l, int n, int m)`, `f10(void * restrict in, void * restrict out, int l, int n, int m)`, `f11(void * restrict in, void * restrict out, int l, int n, int m)`, `f12(void * restrict in, void * restrict out, int l, int n, int m)`. Key RVV intrinsics include `__riscv_vle64_v_i64m1`, `__riscv_vle64_v_i64m2`, `__riscv_vle64_v_i64m4`, `__riscv_vle64_v_i64m8`, `__riscv_vle64_v_u64m1`, `__riscv_vle64_v_u64m2`, `__riscv_vle64_v_u64m4`, `__riscv_vle64_v_u64m8`, `__riscv_vse64_v_i64m1`, `__riscv_vse64_v_i64m2` plus 6 more intrinsics. Important vector or mask data types are `vint64m1_t`, `vint64m2_t`, `vint64m4_t`, `vint64m8_t`, `vuint64m1_t`, `vuint64m2_t`, `vuint64m4_t`, `vuint64m8_t`.

## Control Flow
The visible control flow contains 24 `for` loops. A typical execution path establishes or reuses a vector configuration, performs the listed intrinsic operations, and then relies on the testsuite scan directives to verify how many `vsetvli`/`vsetivli` instructions survived optimization.

## Dependencies
The source depends on the local wrapper header `riscv_vector.h`, which in turn shields tests from host-library `stdint.h` differences on RV32 configurations. Its compile-only contract also depends on the exact target flags in `dg-options`, especially RV32 GCV selection, scalable vector bits, and the disabled optimization passes that reduce unrelated code motion. Semantically it depends on GCC recognizing the RVV intrinsic names and mapping them to the expected SEW/LMUL/tail/mask policy encoded in the eventual `vsetvli` or `vsetivli`.

## Integration Points
The file integrates with the GCC testsuite `dg` harness through `dg-do`, `dg-options`, and `dg-final` directives rather than through a runtime test driver. Its main pass integration is via instruction-count assertions that constrain the `vsetvl` optimizer output.

## Risks
The strongest fragility is exact pattern matching against emitted assembler or dumps; harmless instruction scheduling, register allocation, naming, or policy-printing changes can flip the test even if generated code remains correct. Because the testcase is designed around reuse or motion of vector-length state through loops, small CFG or LICM changes in the compiler can alter the expected number and placement of setup instructions.

## Test/Build Signals
Build signal summary: `dg-do compile` `dg-options -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2` final scan checks: `scan-assembler-times {\.L[0-9]+\:\s+vle64\.v\s+v[0-9]+,\s*0\s*\([a-x0-9]+\)} 8 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e64,\s*m1,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e64,\s*m2,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e64,\s*m4,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e64,\s*m8,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }` Immediate constants visible in the source include `0`, `17`, `2`, `8`, `9`; these often correspond directly to AVL choices or fixed offsets that the scan regexes expect to survive lowering.
