# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/ffload-1.c

## Purpose
This `ffload` test exercises fault-first or related load sequences where the hardware can report a new vector length. The important behavior is whether the `vsetvl` machinery preserves tail/mask state and avoids redundant moves while consuming the returned AVL. In this file, the exercised entry point is `f`. The body drives the pass through vector loads, vector stores, fault-first loads, mask loads, with 4 distinct intrinsic spellings visible in the source.

## Important APIs/Data Structures
The callable surface in the file is `f(int8_t * restrict in, int8_t * restrict out, int n, int cond,size_t *new_vl,size_t *new_vl2)`. Key RVV intrinsics include `__riscv_vle8_v_i8mf8`, `__riscv_vle8ff_v_i8mf8_tumu`, `__riscv_vlm_v_b64`, `__riscv_vse8_v_i8mf8`. Important vector or mask data types are `vbool64_t`, `vint8mf8_t`.

## Control Flow
The file is essentially straight-line code, so the interesting control flow happens in GCC after the front end lowers the intrinsics into RVV operations. A typical execution path establishes or reuses a vector configuration, performs the listed intrinsic operations, and then relies on the testsuite scan directives to verify how many `vsetvli`/`vsetivli` instructions survived optimization.

## Dependencies
The source depends on the local wrapper header `riscv_vector.h`, which in turn shields tests from host-library `stdint.h` differences on RV32 configurations. Its compile-only contract also depends on the exact target flags in `dg-options`, especially RV32 GCV selection, scalable vector bits, and the disabled optimization passes that reduce unrelated code motion. Semantically it depends on GCC recognizing the RVV intrinsic names and mapping them to the expected SEW/LMUL/tail/mask policy encoded in the eventual `vsetvli` or `vsetivli`.

## Integration Points
The file integrates with the GCC testsuite `dg` harness through `dg-do`, `dg-options`, and `dg-final` directives rather than through a runtime test driver. Its main pass integration is via instruction-count assertions, negative assembly assertions that constrain the `vsetvl` optimizer output.

## Risks
The strongest fragility is exact pattern matching against emitted assembler or dumps; harmless instruction scheduling, register allocation, naming, or policy-printing changes can flip the test even if generated code remains correct. Fault-first loads are especially sensitive because they couple memory access with a hardware-reported new VL, so bugs can hide in both policy handling and propagation of the returned length.

## Test/Build Signals
Build signal summary: `dg-do compile` `dg-options -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32 -fno-tree-vectorize -fno-schedule-insns -fno-schedule-insns2` final scan checks: `scan-assembler-times {vsetvli\s+zero,\s*[a-x0-9]+,\s*e8,\s*mf8,\s*tu,\s*mu} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-times {csrr} 2 { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }`; `scan-assembler-not {vmv} { target { no-opts "-O0" no-opts "-g" no-opts "-funroll-loops" } }` Immediate constants visible in the source include `100`, `101`, `2`, `200`, `9`; these often correspond directly to AVL choices or fixed offsets that the scan regexes expect to survive lowering.
