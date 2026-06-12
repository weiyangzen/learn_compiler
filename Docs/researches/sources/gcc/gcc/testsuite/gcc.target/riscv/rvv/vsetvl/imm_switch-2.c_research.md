# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/imm_switch-2.c

## Purpose
This `imm_switch` test uses branchy control flow to check whether immediate vector configurations survive `switch`-style path selection without being duplicated or lost. The focus is on CFG-sensitive reuse of `vsetivli` state. In this file, the exercised entry point is `f`. The body drives the pass through vector loads, vector stores, with 7 distinct intrinsic spellings visible in the source.

## Important APIs/Data Structures
The callable surface in the file is `f(void * restrict in, void * restrict out, void * restrict mask_in, int n)`. Key RVV intrinsics include `__riscv_vle16_v_i16mf2`, `__riscv_vle32_v_f32mf2`, `__riscv_vle32_v_i32mf2`, `__riscv_vle32_v_i32mf2_tumu`, `__riscv_vse16_v_i16mf2`, `__riscv_vse32_v_f32mf2`, `__riscv_vse32_v_i32mf2`. Important vector or mask data types are `vbool64_t`, `vfloat32mf2_t`, `vint16mf2_t`, `vint32mf2_t`.

## Control Flow
The visible control flow contains 1 `for` loop. A typical execution path establishes or reuses a vector configuration, performs the listed intrinsic operations, and then relies on the testsuite scan directives to verify how many `vsetvli`/`vsetivli` instructions survived optimization.

## Dependencies
The source depends on the local wrapper header `riscv_vector.h`, which in turn shields tests from host-library `stdint.h` differences on RV32 configurations. Its compile-only contract also depends on the exact target flags in `dg-options`, especially RV32 GCV selection, scalable vector bits, and the disabled optimization passes that reduce unrelated code motion. Semantically it depends on GCC recognizing the RVV intrinsic names and mapping them to the expected SEW/LMUL/tail/mask policy encoded in the eventual `vsetvli` or `vsetivli`.

## Integration Points
The file integrates with the GCC testsuite `dg` harness through `dg-do`, `dg-options`, and `dg-final` directives rather than through a runtime test driver. Its main pass integration is via instruction-count assertions that constrain the `vsetvl` optimizer output.

## Risks
The strongest fragility is exact pattern matching against emitted assembler or dumps; harmless instruction scheduling, register allocation, naming, or policy-printing changes can flip the test even if generated code remains correct.

## Test/Build Signals
Build signal summary: `dg-do compile` `dg-options -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-schedule-insns -fno-schedule-insns2` final scan checks: `scan-assembler-times {vsetivli\s+zero,\s*13,\s*e32,\s*mf2,\s*tu,\s*mu} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*19,\s*e32,\s*mf2,\s*t[au],\s*m[au]} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetivli\s+zero,\s*19,\s*e16,\s*mf2,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e32,\s*mf2,\s*t[au],\s*m[au]} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {vsetvli} 1 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }` The source uses approximately 2 pointer-based vector lvalue cast patterns, which is typical for tests that want direct loads/stores without higher-level library abstractions. Immediate constants visible in the source include `0`, `1`, `10000`, `13`, `19`, `2`, `200`, `4`, `9`; these often correspond directly to AVL choices or fixed offsets that the scan regexes expect to survive lowering.
