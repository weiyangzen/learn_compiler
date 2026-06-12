# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat/vec_sat_binary_vvx_run.h

## Purpose
This header provides a generic `main` routine for saturating arithmetic runtime tests. It converts per-test macro definitions into a uniform loop that runs each case and aborts on any mismatch.

## Important APIs/data structures
Functions under test: main. Macro surface: HAVE_DEFINED_VEC_SAT_BINARY_VVX_RUN_H. File-scope state includes out, op_2.

## Control flow
Execution walks `test_data`, binds the current operand and expected arrays, calls the macro-selected implementation under `RUN_VEC_SAT_BINARY`, and then compares every lane of the produced output buffer against the expected reference. Visible structure counts: 2 loop construct(s), 1 conditional construct(s), 0 `goto` use(s).

## Dependencies
The source is largely self-contained and relies mainly on the GCC C front end plus the DejaGnu testsuite harness. The saturating-arithmetic cases depend on shared helper headers in the same `sat/` directory for macro expansion, data fixtures, and runtime validation.

## Integration points
Individual `sat/*run*.c` files configure this harness by defining `T`, `N`, `RUN_VEC_SAT_BINARY`, and `test_data` before including the header. That makes the header the common runtime adapter between macro-generated kernels and concrete fixture tables.

## Risks
Because the header is shared, any indexing or type mismatch here can create broad false negatives across many runtime files. The contract relies on callers defining the expected macros exactly.

## Test/build signals
Runtime self-checks use `__builtin_abort` in 1 location(s). Visible size signals: 27 source lines, 2 loop construct(s), 1 conditional construct(s), 0 attribute marker(s).
