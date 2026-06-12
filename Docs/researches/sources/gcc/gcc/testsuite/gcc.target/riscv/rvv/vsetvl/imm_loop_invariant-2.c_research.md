# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/imm_loop_invariant-2.c

## Purpose
This `imm_loop_invariant` case verifies that immediate AVL configurations can be hoisted or reused as loop-invariant state when the vector mode is stable. The loops are a vehicle for observing whether `vsetivli` stays outside hot paths or is emitted only where needed. In this file, the exercised entry points are `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`, `f12`, `f13`, `f14`. The body drives the pass through vector loads, vector stores, with 24 distinct intrinsic spellings visible in the source.

## Important APIs/Data Structures
The callable surface in the file is `f3(void * restrict in, void * restrict out, int l, int n, int m)`, `f4(void * restrict in, void * restrict out, int l, int n, int m)`, `f5(void * restrict in, void * restrict out, int l, int n, int m)`, `f6(void * restrict in, void * restrict out, int l, int n, int m)`, `f7(void * restrict in, void * restrict out, int l, int n, int m)`, `f8(void * restrict in, void * restrict out, int l, int n, int m)`. Key RVV intrinsics include `__riscv_vle16_v_i16m1`, `__riscv_vle16_v_i16m2`, `__riscv_vle16_v_i16m4`, `__riscv_vle16_v_i16m8`, `__riscv_vle16_v_i16mf2`, `__riscv_vle16_v_i16mf4`, `__riscv_vle16_v_u16m1`, `__riscv_vle16_v_u16m2`, `__riscv_vle16_v_u16m4`, `__riscv_vle16_v_u16m8` plus 14 more intrinsics. Important vector or mask data types are `vint16m1_t`, `vint16m2_t`, `vint16m4_t`, `vint16m8_t`, `vint16mf2_t`, `vint16mf4_t`, `vuint16m1_t`, `vuint16m2_t`, `vuint16m4_t`, `vuint16m8_t` plus 2 more vector types.

## Control Flow
The visible control flow contains 36 `for` loops. A typical execution path establishes or reuses a vector configuration, performs the listed intrinsic operations, and then relies on the testsuite scan directives to verify how many `vsetvli`/`vsetivli` instructions survived optimization.

## Dependencies
The source depends on the local wrapper header `riscv_vector.h`, which in turn shields tests from host-library `stdint.h` differences on RV32 configurations. Its compile-only contract also depends on the exact target flags in `dg-options`, especially RV32 GCV selection, scalable vector bits, and the disabled optimization passes that reduce unrelated code motion. Semantically it depends on GCC recognizing the RVV intrinsic names and mapping them to the expected SEW/LMUL/tail/mask policy encoded in the eventual `vsetvli` or `vsetivli`.

## Integration Points
The file integrates with the GCC testsuite `dg` harness through `dg-do`, `dg-options`, and `dg-final` directives rather than through a runtime test driver. Its main pass integration is via instruction-count assertions that constrain the `vsetvl` optimizer output.

## Risks
The strongest fragility is exact pattern matching against emitted assembler or dumps; harmless instruction scheduling, register allocation, naming, or policy-printing changes can flip the test even if generated code remains correct. Because the testcase is designed around reuse or motion of vector-length state through loops, small CFG or LICM changes in the compiler can alter the expected number and placement of setup instructions.

## Test/Build Signals
Build signal summary: `dg-do compile` `dg-options -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2` final scan checks: `scan-assembler-times {\.L[0-9]+\:\s+vle16\.v\s+v[0-9]+,\s*0\s*\([a-x0-9]+\)} 12 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e16,\s*mf4,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e16,\s*mf2,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e16,\s*m1,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e16,\s*m2,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }` Immediate constants visible in the source include `0`, `12`, `17`, `2`, `9`; these often correspond directly to AVL choices or fixed offsets that the scan regexes expect to survive lowering.
