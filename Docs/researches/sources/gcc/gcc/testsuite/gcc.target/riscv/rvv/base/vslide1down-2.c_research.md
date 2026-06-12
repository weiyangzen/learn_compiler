# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vslide1down-2.c

## Purpose
Checks masked `vslide1down.vx` intrinsic lowering for 64-bit integer vector groups across several Zve64 extension combinations, with explicit `vsetvli` and instruction-shape expectations.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vslide1down_vx_i64m1_m, __riscv_vslide1down_vx_i64m2_m, __riscv_vslide1down_vx_i64m4_m, __riscv_vslide1down_vx_i64m8_m

## Control Flow
Each of the four wrappers forwards its operands directly to one masked `vslide1down` intrinsic for a different LMUL-sized vector group. There are no loops or branches; the test is entirely about emitted `vsetvli` and `vslide1down` instructions.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv32gc_zve64d -mabi=ilp32d -O3 -fno-schedule-insns -fno-schedule-insns2

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv32gc_zve64d -mabi=ilp32d -O3 -fno-schedule-insns -fno-schedule-insns2. Assembler/body signals: scan-assembler-times {vseti?vli\s+[a-z0-9]+,\s*[a-z0-9]+,\s*e[0-9]+,\s*mf?[1248],\s*t[au],\s*m[au]\s+vslide1down\.[ivxfswum.]+\s+.
