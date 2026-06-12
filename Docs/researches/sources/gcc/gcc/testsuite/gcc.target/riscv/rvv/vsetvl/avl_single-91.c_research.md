# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/avl_single-91.c

## Purpose
This `avl_single` test stresses single-AVL reasoning in the RISC-V RVV `vsetvl` pass. It checks whether the compiler can keep one active vector-length configuration across nearby operations, or intentionally emit a fresh configuration when AVL, SEW, LMUL, tail policy, or mask policy changes. In this file, the exercised entry point is `f3`. The body drives the pass through vector loads, vector stores, floating-point vector lane/value ops, with 7 distinct intrinsic spellings visible in the source.

## Important APIs/Data Structures
The callable surface in the file is `f3(int8_t * restrict in, int8_t * restrict out, int n, int m, unsigned cond, size_t vl, float scalar)`. Key RVV intrinsics include `__riscv_vfmv_f_s_f32m1_f32`, `__riscv_vfmv_s_f_f32m1_tu`, `__riscv_vfmv_s_f_f32mf2_tu`, `__riscv_vle32_v_f32mf2`, `__riscv_vle32_v_f32mf2_tumu`, `__riscv_vse32_v_f32mf2`, `__riscv_vse32_v_f32mf2_m`. Important vector or mask data types are `vbool64_t`, `vfloat32m1_t`, `vfloat32mf2_t`.

## Control Flow
The visible control flow contains 2 `for` loops. A typical execution path establishes or reuses a vector configuration, performs the listed intrinsic operations, and then relies on the testsuite scan directives to verify how many `vsetvli`/`vsetivli` instructions survived optimization.

## Dependencies
The source depends on the local wrapper header `riscv_vector.h`, which in turn shields tests from host-library `stdint.h` differences on RV32 configurations. Its compile-only contract also depends on the exact target flags in `dg-options`, especially RV32 GCV selection, scalable vector bits, and the disabled optimization passes that reduce unrelated code motion. Semantically it depends on GCC recognizing the RVV intrinsic names and mapping them to the expected SEW/LMUL/tail/mask policy encoded in the eventual `vsetvli` or `vsetivli`.

## Integration Points
The file integrates with the GCC testsuite `dg` harness through `dg-do`, `dg-options`, and `dg-final` directives rather than through a runtime test driver. Its main pass integration is via instruction-count assertions that constrain the `vsetvl` optimizer output.

## Risks
The strongest fragility is exact pattern matching against emitted assembler or dumps; harmless instruction scheduling, register allocation, naming, or policy-printing changes can flip the test even if generated code remains correct. Because the testcase is designed around reuse or motion of vector-length state through loops, small CFG or LICM changes in the compiler can alter the expected number and placement of setup instructions.

## Test/Build Signals
Build signal summary: `dg-do compile` `dg-options -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2 -fno-tree-vectorize -frename-registers` final scan checks: `scan-assembler-times {vsetivli\s+zero,\s*3,\s*e32,\s*m1,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-O1" no-opts "-g" no-opts "-funroll-loops...`; `scan-assembler-times {vsetivli\s+zero,\s*3,\s*e32,\s*mf2,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-O1" no-opts "-g" no-opts "-funroll-loop...`; `scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-O1" no-opts "-g" no-opts "-funrol...`; `scan-assembler-times {vsetvli\s+zero,\s*[a-x0-9]+,\s*e32,\s*mf2,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-O1" no-opts "-g" no-opts "-funro...`; `scan-assembler-times {vsetvli} 3 { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-g" no-opts "-funroll-loops" } }` The source uses approximately 2 pointer-based vector lvalue cast patterns, which is typical for tests that want direct loads/stores without higher-level library abstractions. Immediate constants visible in the source include `0`, `1`, `2`, `200`, `3`, `300`, `300000`, `9`; these often correspond directly to AVL choices or fixed offsets that the scan regexes expect to survive lowering.
