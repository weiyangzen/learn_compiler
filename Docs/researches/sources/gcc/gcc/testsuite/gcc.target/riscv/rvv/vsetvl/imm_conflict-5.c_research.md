# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/imm_conflict-5.c

## Purpose
This `imm_conflict` case creates competing immediate vector configurations so the `vsetvl` optimizer must decide when reuse is invalid. It ensures the pass does not over-propagate a stale immediate configuration into an incompatible operation. In this file, the exercised entry point is `f`. The body drives the pass through vector loads, vector stores, with 7 distinct intrinsic spellings visible in the source.

## Important APIs/Data Structures
The callable surface in the file is `f(void * restrict in, void * restrict out, int n, int cond) { if (n > cond)`. Key RVV intrinsics include `__riscv_vle16_v_i16mf2`, `__riscv_vle32_v_i32m1`, `__riscv_vle8_v_i8mf8`, `__riscv_vle8_v_i8mf8_tu`, `__riscv_vse16_v_i16mf2`, `__riscv_vse32_v_i32m1`, `__riscv_vse8_v_i8mf8`. Important vector or mask data types are `vint16mf2_t`, `vint32m1_t`, `vint8mf8_t`.

## Control Flow
The visible control flow contains 4 `for` loops, 1 `if` branch. A typical execution path establishes or reuses a vector configuration, performs the listed intrinsic operations, and then relies on the testsuite scan directives to verify how many `vsetvli`/`vsetivli` instructions survived optimization.

## Dependencies
The source depends on the local wrapper header `riscv_vector.h`, which in turn shields tests from host-library `stdint.h` differences on RV32 configurations. Its compile-only contract also depends on the exact target flags in `dg-options`, especially RV32 GCV selection, scalable vector bits, and the disabled optimization passes that reduce unrelated code motion. Semantically it depends on GCC recognizing the RVV intrinsic names and mapping them to the expected SEW/LMUL/tail/mask policy encoded in the eventual `vsetvli` or `vsetivli`.

## Integration Points
The file integrates with the GCC testsuite `dg` harness through `dg-do`, `dg-options`, and `dg-final` directives rather than through a runtime test driver.

## Risks
The strongest fragility is exact pattern matching against emitted assembler or dumps; harmless instruction scheduling, register allocation, naming, or policy-printing changes can flip the test even if generated code remains correct.

## Test/Build Signals
Build signal summary: `dg-do compile` `dg-options -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize -fno-schedule-insns -fno-schedule-insns2` final scan checks: `scan-assembler {vsetivli\s+zero,\s*5,\s*e8,\s*mf8,\s*tu,\s*m[au]} { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler {vsetivli\s+zero,\s*19,\s*e32,\s*m1,\s*t[au],\s*m[au]} { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler {vsetivli\s+zero,\s*8,\s*e32,\s*m1,\s*t[au],\s*m[au]} { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au]} { target { no-opts "-O0" no-opts "-O1" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-opts "-g"...` The source uses approximately 2 pointer-based vector lvalue cast patterns, which is typical for tests that want direct loads/stores without higher-level library abstractions. Immediate constants visible in the source include `0`, `1000`, `19`, `2000`, `3000`, `5`, `600`, `700`, `8`, `9`; these often correspond directly to AVL choices or fixed offsets that the scan regexes expect to survive lowering.
