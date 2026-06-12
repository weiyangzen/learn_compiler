# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vl-use-ice.c

## Purpose
Regression test for using the result of `__riscv_vsetvl_e32m1` as a scalar argument to another intrinsic. The file is checking that this does not confuse the front end or trigger an internal compiler error.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vsetvl_e32m1, __riscv_vmv_v_x_i32m1, __riscv_vse32_v_i32m1

## Control Flow
The function first computes `vl` with `__riscv_vsetvl_e32m1(avl)`, then reuses that value as a scalar operand to `__riscv_vmv_v_x_i32m1`, and finally stores the result. The sequence is intentionally odd so the front end/backend handshake around `vl` is stressed.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -O3 -march=rv64gcv -mabi=lp64d

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -O3 -march=rv64gcv -mabi=lp64d.
