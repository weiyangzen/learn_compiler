# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_back_prop-29.c

## Purpose
This `vlmax_back_prop` case checks backward propagation of VLMAX-derived state. The pass should recognize when a prior or later operation fixes VL to the architectural maximum for a mode and use that fact to simplify surrounding `vsetvli` emission. In this file, the exercised entry point is `f`.

## Important APIs/Data Structures
The callable surface in the file is `f(void * restrict in, void * restrict out, void * restrict in2, void * restrict out2, int n, int cond) { if (cond == 0)`. Important vector or mask data types are `vbool16_t`, `vbool1_t`, `vbool2_t`, `vbool32_t`, `vbool4_t`, `vbool64_t`, `vbool8_t`, `vfloat32mf2_t`, `vint16mf4_t`, `vint8mf8_t` plus 2 more vector types.

## Control Flow
The visible control flow contains 2 `for` loops, 1 `if` branch.

## Dependencies
The source depends on the local wrapper header `riscv_vector.h`, which in turn shields tests from host-library `stdint.h` differences on RV32 configurations. Its compile-only contract also depends on the exact target flags in `dg-options`, especially RV32 GCV selection, scalable vector bits, and the disabled optimization passes that reduce unrelated code motion.

## Integration Points
The file integrates with the GCC testsuite `dg` harness through `dg-do`, `dg-options`, and `dg-final` directives rather than through a runtime test driver. Its main pass integration is via instruction-count assertions that constrain the `vsetvl` optimizer output.

## Risks
The strongest fragility is exact pattern matching against emitted assembler or dumps; harmless instruction scheduling, register allocation, naming, or policy-printing changes can flip the test even if generated code remains correct. Because the testcase is designed around reuse or motion of vector-length state through loops, small CFG or LICM changes in the compiler can alter the expected number and placement of setup instructions.

## Test/Build Signals
Build signal summary: `dg-do compile` `dg-options -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize` final scan checks: `scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-o...`; `scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf4,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-o...`; `scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf2,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-o...`; `scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*m8,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-op...`; `scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*m4,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-op...` The source uses approximately 13 pointer-based vector lvalue cast patterns, which is typical for tests that want direct loads/stores without higher-level library abstractions. Immediate constants visible in the source include `0`, `1`, `100`, `1000`, `100000`, `11`, `2`, `2000`, `3000`, `4000`; these often correspond directly to AVL choices or fixed offsets that the scan regexes expect to survive lowering.
