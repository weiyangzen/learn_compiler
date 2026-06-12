# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vlmul_ext-2.c

## Purpose
Smoke test for LMUL-extension front-end typing at `-O0`, ensuring the intrinsic can be called and assigned without relying on optimized instruction shaping.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vlmul_ext_v_i8mf8_i8mf4

## Control Flow
The file is a minimal `-O0` smoke test: one function calls a LMUL-extension intrinsic and stores the result in a local, without any assembly-shape assertions.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv64gcv -mabi=lp64d -O0

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64gcv -mabi=lp64d -O0.
