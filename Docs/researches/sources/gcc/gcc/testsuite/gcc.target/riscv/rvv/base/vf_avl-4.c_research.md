# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vf_avl-4.c

## Purpose
Checks that a small local FP array can be loaded/stored as a vector without synthesizing intermediate `vmv` instructions when AVL is statically known.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vle32_v_f32m1, __riscv_vse32_v_f32m1

## Control Flow
The function creates a four-element local FP array, loads it with one vector load intrinsic, and stores it back out. Flow is straight-line; the file exists to observe how the compiler handles a fixed-length in-memory vector literal.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -O3 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=zvl

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -O3 -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=zvl. Assembler/body signals: scan-assembler-not {vmv.
