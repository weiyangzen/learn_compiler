# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/sat/vec_sat_data.h

## Purpose
This header centralizes concrete input and expected-output tables for saturating arithmetic runtime tests. It gives the run harnesses stable edge-case vectors around zero, extrema, overflow boundaries, and immediate values.

## Important APIs/data structures
Macro surface: HAVE_DEFINE_VEC_SAT_DATA_H, N, TEST_UNARY_DATA, TEST_UNARY_DATA_WRAP, TEST_UNARY_STRUCT_NAME, TEST_UNARY_STRUCT_DECL, TEST_UNARY_STRUCT, TEST_BINARY_DATA_NAME. Named types/helpers: TEST_UNARY_STRUCT_NAME. File-scope state includes in, expect, out, x, b.

## Control flow
There is no executable control flow beyond include-guard handling. The operational behavior comes from large statically initialized arrays and helper struct macros that shape how runtime tests access `in`, `expect`, and `out` buffers.

## Dependencies
The source is largely self-contained and relies mainly on the GCC C front end plus the DejaGnu testsuite harness. The saturating-arithmetic cases depend on shared helper headers in the same `sat/` directory for macro expansion, data fixtures, and runtime validation.

## Integration points
Runtime cases under `sat/` include this header after choosing element types and macro aliases. The data layout is therefore part of the contract between thin run wrappers, `vec_sat_arith.h`, and the generic `vec_sat_binary_*_run.h` main functions.

## Risks
The main risk is fixture drift: if array dimensions, naming macros, or boundary values stop matching the generated kernels, runtime tests can fail for harness reasons instead of backend behavior.

## Test/build signals
Visible size signals: 2496 source lines, 0 loop construct(s), 0 conditional construct(s), 0 attribute marker(s).
