# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_arith.h

## Purpose
This header is the macro library behind the scalar RISC-V saturation arithmetic tests. It encodes multiple equivalent source-level formulations for unsigned/signed saturating add, subtract, and multiply so the compiler can be checked for normalization into the expected internal saturating operations.

## Important APIs/Data Structures
The important API surface is macro-based, not function-based. Key entry points include DEF_SAT_U_ADD_FMT_1, DEF_SAT_U_ADD_FMT_1_WRAP, DEF_SAT_U_ADD_FMT_2, DEF_SAT_U_ADD_FMT_2_WRAP, DEF_SAT_U_ADD_FMT_3, DEF_SAT_U_ADD_FMT_3_WRAP, DEF_SAT_U_ADD_FMT_4, DEF_SAT_U_ADD_FMT_4_WRAP, DEF_SAT_U_ADD_FMT_5, DEF_SAT_U_ADD_FMT_5_WRAP, and 200 more. Each `DEF_...` macro emits a `noinline` helper with a fixed idiom, while the paired `RUN_...` macro names give the run tests a uniform way to invoke the generated helper.

## Control Flow
Each macro expands into a tiny arithmetic helper. Control flow varies by format: some versions use compare-and-select idioms, some use temporary wider types, and some use builtins such as `__builtin_add_overflow` or `__builtin_mul_overflow`; together they let GCC prove that different source shapes are equivalent to saturating semantics.

## Dependencies
The header depends on `stdint-gcc.h`, `stdbool.h`, and on `__riscv_xlen` to expose `uint128_t` only on 64-bit targets. Downstream compile tests and run tests depend on the generated function names staying stable because they are referenced through wrapper macros from the testsuite sources.

## Integration Points
Every `sat_s_add*` testcase in this work item includes this header and instantiates one or more of its macros. GCC optimization passes are the real integration target: compile-only tests scan optimized dumps for `.SAT_ADD`, while run tests combine these helpers with datasets from `sat_arith_data.h`.

## Risks
Because behavior is mostly macro-generated, small edits can affect many tests at once. Signed overflow corner cases, xlen-dependent widened intermediates, or builtin-expansion changes could alter whether GCC recognizes the pattern even if the arithmetic remains functionally correct.

## Test/Build Signals
This header is not tested directly. Its signals come from downstream tests: successful macro expansion, optimized dump matches for `.SAT_ADD`, absence of unexpected local labels in assembly, and runtime agreement with the dataset-driven harnesses.

