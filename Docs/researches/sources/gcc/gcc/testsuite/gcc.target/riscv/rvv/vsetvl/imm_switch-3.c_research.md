# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/imm_switch-3.c

## Purpose
This `imm_switch` test uses branchy control flow to check whether immediate vector configurations survive `switch`-style path selection without being duplicated or lost. The focus is on CFG-sensitive reuse of `vsetivli` state. In this file, the exercised entry point is `f`. The body drives the pass through vector loads, vector stores, with 27 distinct intrinsic spellings visible in the source.

## Important APIs/Data Structures
The callable surface in the file is `f(int * restrict in, int * restrict out, void * restrict mask_in, int n)`. Key RVV intrinsics include `__riscv_vle32_v_i32m1`, `__riscv_vle32_v_i32m2`, `__riscv_vle32_v_i32m4`, `__riscv_vle32_v_i32m8`, `__riscv_vle32_v_i32mf2`, `__riscv_vle8_v_i8m1`, `__riscv_vle8_v_i8m2`, `__riscv_vle8_v_i8m4`, `__riscv_vle8_v_i8m8`, `__riscv_vle8_v_i8mf2` plus 17 more intrinsics. Important vector or mask data types are `vbool64_t`, `vint32m1_t`, `vint32m2_t`, `vint32m4_t`, `vint32m8_t`, `vint32mf2_t`, `vint8m1_t`, `vint8m2_t`, `vint8m4_t`, `vint8m8_t` plus 8 more vector types.

## Control Flow
The visible control flow contains 1 `for` loop. A typical execution path establishes or reuses a vector configuration, performs the listed intrinsic operations, and then relies on the testsuite scan directives to verify how many `vsetvli`/`vsetivli` instructions survived optimization.

## Dependencies
The source depends on the local wrapper header `riscv_vector.h`, which in turn shields tests from host-library `stdint.h` differences on RV32 configurations. Its compile-only contract also depends on the exact target flags in `dg-options`, especially RV32 GCV selection, scalable vector bits, and the disabled optimization passes that reduce unrelated code motion. Semantically it depends on GCC recognizing the RVV intrinsic names and mapping them to the expected SEW/LMUL/tail/mask policy encoded in the eventual `vsetvli` or `vsetivli`.

## Integration Points
The file integrates with the GCC testsuite `dg` harness through `dg-do`, `dg-options`, and `dg-final` directives rather than through a runtime test driver. Its main pass integration is via instruction-count assertions that constrain the `vsetvl` optimizer output.

## Risks
The strongest fragility is exact pattern matching against emitted assembler or dumps; harmless instruction scheduling, register allocation, naming, or policy-printing changes can flip the test even if generated code remains correct.

## Test/Build Signals
Build signal summary: `dg-do compile` `dg-options -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-move-loop-invariants` final scan checks: `scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*0,\s*e8,\s*mf8,\s*tu,\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*7,\s*e8,\s*mf8,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*17,\s*e8,\s*mf8,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*27,\s*e8,\s*mf8,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }` The source uses approximately 11 pointer-based vector lvalue cast patterns, which is typical for tests that want direct loads/stores without higher-level library abstractions. Immediate constants visible in the source include `0`, `1`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`; these often correspond directly to AVL choices or fixed offsets that the scan regexes expect to survive lowering.
