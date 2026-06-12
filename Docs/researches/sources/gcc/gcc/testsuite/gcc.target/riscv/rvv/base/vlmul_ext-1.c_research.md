# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vlmul_ext-1.c

## Purpose
Checks LMUL-extension helper intrinsics that widen a smaller register group into a larger one, with exact expectations on whole-register move instructions used for the expansion.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vlmul_ext_v_i16mf4_i16m8, __riscv_vlmul_ext_v_i64m2_i64m8

## Control Flow
The file consists of two direct wrappers. Each takes a smaller-LMUL vector and returns the result of one LMUL-extension intrinsic; exact whole-register move counts are used as the oracle.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64gcv -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2. Assembler/body signals: scan-assembler-times {vmv1r.v\s+v[0-9]+,\s*v[0-9]+; scan-assembler-times {vmv2r.v\s+v[0-9]+,\s*v[0-9]+.
