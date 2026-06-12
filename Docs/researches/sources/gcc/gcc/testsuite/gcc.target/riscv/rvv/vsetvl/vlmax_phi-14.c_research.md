# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/vsetvl/vlmax_phi-14.c

## Purpose
Stresses CFG merge handling for VLMAX vector state. Each function mixes branch-specific vector operations with a following loop so GCC must carry the correct merged vtype/vl state through phi nodes without inserting extra `vsetvli` in the hot path.

## Important APIs/data structures
- Functions/wrappers: f, f2, f3, f4, f5, f6, f7.
- Vector and mask types: vbool64_t, vbool32_t, vbool16_t, vbool8_t, vbool4_t, vbool2_t, vbool1_t.

## Control flow
Top-level entry points are f, f2, f3, f4, f5, f6, f7. The file contains 7 loop construct(s), which is the main place where vector configuration reuse or reinsertion is exercised. Control reaches vector code through 21 `if`/`else` decision point(s).

## Dependencies
Direct includes: "riscv_vector.h". Build options require RISC-V targets/features such as scalable, rv32gcv, ilp32. The RVV tests depend on `riscv_vector.h`, the DejaGnu `dg-*` harness, and a GCC configuration that recognizes the requested `-march`, `-mabi`, and vector-bit settings.

## Integration points
The testcase connects C intrinsic usage to GCC's RVV `insert-vsetvl` and instruction selection passes; success is measured by final assembly or RTL-dump shape rather than by execution. Integration with the testsuite harness is encoded through 7 scan directive(s) that match assembler text or pass dumps.

## Risks
The assertions are text-pattern based, so benign backend changes in register allocation, scheduling, or mnemonic formatting can break the test without changing semantics. These files are tightly coupled to current `insert-vsetvl` heuristics; changes to CFG cleanup, loop unrolling, or tail-policy defaults can shift the expected `vsetvli` count.

## Test/build signals
DejaGnu directives present: /* { dg-do compile } */, /* { dg-options "-mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32" } */, /* { dg-final { scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf8,\s*t[au],\s*m[au]} 4 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-opts "-g" no-opts "-flto" } } } } */, /* { dg-final { scan-assembler-times {vsetvli\s+[a-x0-9]+,\s*zero,\s*e8,\s*mf4,\s*t[au],\s*m[au]} 4 { target { no-opts "-O0" no-opts "-Os" no-opts "-Oz" no-opts "-funroll-loops" no-opts "-g" no-opts "-flto" } } } } */, and 5 more. Compilation is driven by options such as -mrvv-vector-bits=scalable -march=rv32gcv -mabi=ilp32. Post-build validation uses 7 scan directive(s) to match assembler or RTL dump output.
