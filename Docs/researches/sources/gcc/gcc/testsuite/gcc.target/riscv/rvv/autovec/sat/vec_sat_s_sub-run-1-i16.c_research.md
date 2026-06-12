# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat/vec_sat_s_sub-run-1-i16.c

## Purpose
This file is a GCC testsuite runtime testcase named `vec_sat_s_sub-run-1-i16.c` under `sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat`. DejaGNU drives it as a `run target riscv_v` case, and the embedded directives define the expected RVV-specific outcome. It exists to lock down signed saturating subtraction autovectorization. The testcase surface is mostly macro-generated through RUN_VEC_SAT_BINARY. Scenario-shaping compiler options include -std=c99.

## Important APIs/data structures
- Preprocessor-generated API surface: RUN_VEC_SAT_BINARY.
- Local macro definitions shaping the testcase: T, T1, T2, test_data, RUN_VEC_SAT_BINARY.
- Direct include dependencies that provide the effective API: "vec_sat_arith.h", "vec_sat_data.h", "vec_sat_binary_vvv_run.h".

## Control flow
- Execution typically prepares fixed inputs, invokes a macro-generated vector helper, and aborts on any mismatch so runtime semantics stay explicit.

## Dependencies
- DejaGNU action and target gating come from `dg-do run target riscv_v` with effective-target requirements none.
- In-source compiler-option dependencies: -std=c99.
- Source-level include dependencies: "vec_sat_arith.h", "vec_sat_data.h", "vec_sat_binary_vvv_run.h".
- Local macro definitions that shape the testcase: T, T1, T2, test_data, RUN_VEC_SAT_BINARY.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler dumps, assembler fragments, or runtime aborts become the pass/fail interface.
- It also depends on neighboring fixture headers such as "vec_sat_arith.h", "vec_sat_data.h", "vec_sat_binary_vvv_run.h", which provide shared macros, data arrays, or generic run harnesses.

## Risks
- Runtime coverage is hand-picked and small, so it proves the listed value patterns rather than the full operand space of the saturating or vectorized operation.

## Test/build signals
- Primary harness mode: `dg-do run target riscv_v`.
- In-source build options: -std=c99.
- The main success signal is successful compilation, linking, or execution under the requested RVV options, with little extra post-processing.
