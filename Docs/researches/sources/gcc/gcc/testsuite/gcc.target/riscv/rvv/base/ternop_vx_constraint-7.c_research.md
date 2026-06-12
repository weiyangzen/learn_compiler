# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/ternop_vx_constraint-7.c

## Purpose
Checks masked tail-undisturbed/mask-undisturbed integer `vmacc.vx` selection for `_tumu` forms, covering both immediate encodability and fallback to `.vv` when a scalar cannot be encoded directly.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vlm_v_b64, __riscv_vle64_v_i64m1, __riscv_vle64_v_i64m1_tu, __riscv_vmacc_vx_i64m1_tumu, __riscv_vse64_v_i64m1

## Control Flow
The file is a bank of small wrappers (7 functions) with no branches or loops. Some wrappers materialize a mask first, optionally fence memory with empty inline asm, and then exercise masked or `_tumu` intrinsic forms. Each wrapper performs a load, one or two RVV operations, and a store; DejaGnu regexes on the preceding comments describe the expected opcode sequence.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv32gcv -mabi=ilp32 -O3

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- Operand-constraint regressions may convert a scalar operand into an unnecessary vector move, or pick a `.vv` form when a `.vx`/`.vf` form should have been used.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv32gcv -mabi=ilp32 -O3. Uses `check-function-bodies` to regex-match entire function bodies. Assembler/body signals: check-function-bodies "**" ""; scan-assembler-not {vmv.
