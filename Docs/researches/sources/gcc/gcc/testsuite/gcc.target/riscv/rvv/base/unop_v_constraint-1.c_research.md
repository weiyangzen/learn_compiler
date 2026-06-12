# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/unop_v_constraint-1.c

## Purpose
Exercises unary negation intrinsics that are expected to lower to `vrsub.vi ..., 0`, covering unmasked, masked, and `_tumu` forms for both 32-bit and 8-bit element sizes.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vle32_v_i32m1, __riscv_vle32_v_i32m1_tu, __riscv_vneg_v_i32m1, __riscv_vneg_v_i32m1_tu, __riscv_vse32_v_i32m1, __riscv_vle32_v_i32m1_m, __riscv_vneg_v_i32m1_m, __riscv_vle32_v_i32m1_tumu, __riscv_vneg_v_i32m1_tumu, __riscv_vle8_v_i8mf8, __riscv_vle8_v_i8mf8_tu, __riscv_vneg_v_i8mf8, and 6 more.

## Control Flow
The file is a bank of small wrappers (6 functions) with no branches or loops. Some wrappers materialize a mask first, optionally fence memory with empty inline asm, and then exercise masked or `_tumu` intrinsic forms. Each wrapper performs a load, one or two RVV operations, and a store; DejaGnu regexes on the preceding comments describe the expected opcode sequence.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv32gcv -mabi=ilp32d -O3

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- Operand-constraint regressions may convert a scalar operand into an unnecessary vector move, or pick a `.vv` form when a `.vx`/`.vf` form should have been used.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv32gcv -mabi=ilp32d -O3. Uses `check-function-bodies` to regex-match entire function bodies. Assembler/body signals: check-function-bodies "**" "".
