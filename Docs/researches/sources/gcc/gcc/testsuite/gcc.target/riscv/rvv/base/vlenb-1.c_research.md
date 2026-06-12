# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vlenb-1.c

## Purpose
Checks address arithmetic built from `__riscv_vlenb()` when storing mask vectors, ensuring offsets based on `vlenb`, `vlenb/2`, and `vlenb/4` still lower cleanly to mask stores.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vlenb
- Builtin: `__riscv_vlenb()` used as byte-stride metadata when forming mask-vector addresses.

## Control Flow
There are four straight-line helpers. Each loads three mask vectors from memory, fences with empty inline asm to preserve ordering, and stores them back using addresses derived from `__riscv_vlenb()` and simple arithmetic variants.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv32gcv -mabi=ilp32d -O3

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv32gcv -mabi=ilp32d -O3. Assembler/body signals: scan-assembler-times {vsm\.v.
