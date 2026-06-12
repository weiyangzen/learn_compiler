# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vle-vl1r.c

## Purpose
Checks that a fixed-length 4-element `vle32` load is recognized as a whole-register load and lowered to `vl1re32.v` rather than a regular `vle32.v`.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vle32_v_f32m1

## Control Flow
The file is one return wrapper around `__riscv_vle32_v_f32m1(a, 4)`. Fixed AVL and direct return are what allow the backend to choose a whole-register load.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -O2 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=zvl

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -O2 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=zvl. Assembler/body signals: scan-assembler-not "vle32"; scan-assembler-times "vl1re32.v" 1.
