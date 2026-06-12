# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_binop.h

## Purpose
This header supplies reusable scalar-vector binary-operation templates for the `vf-*` autovec tests, including straightforward counted loops and more artificial loop bodies used to probe cost-model behavior.

## Important APIs/Data Structures
Key APIs are the macro families declared in this header: RUN_VF_BINOP_CASE_0, DEF_VF_BINOP_REVERSE_CASE_0, RUN_VF_BINOP_REVERSE_CASE_0, DEF_VF_BINOP_WIDEN_CASE_0, RUN_VF_BINOP_WIDEN_CASE_0, VF_BINOP_BODY, VF_BINOP_BODY_X4, VF_BINOP_BODY_X8, VF_BINOP_BODY_X16, VF_BINOP_BODY_X32, VF_BINOP_BODY_X64, DEF_VF_BINOP_CASE_1, VF_BINOP_REVERSE_BODY, VF_BINOP_REVERSE_BODY_X4, VF_BINOP_REVERSE_BODY_X8, VF_BINOP_REVERSE_BODY_X16, VF_BINOP_REVERSE_BODY_X32, VF_BINOP_REVERSE_BODY_X64, DEF_VF_BINOP_REVERSE_CASE_1, DEF_MIN_0, DEF_MIN_1, DEF_MAX_0, DEF_MAX_1, DEF_VF_BINOP_CASE_2, RUN_VF_BINOP_CASE_2, DEF_VF_BINOP_CASE_3, VF_BINOP_FUNC_BODY, VF_BINOP_FUNC_BODY_X4, VF_BINOP_FUNC_BODY_X8, VF_BINOP_FUNC_BODY_X16, VF_BINOP_FUNC_BODY_X32, VF_BINOP_FUNC_BODY_X64, DEF_VF_BINOP_WIDEN_CASE_2, RUN_VF_BINOP_WIDEN_CASE_2. They generate loop kernels for direct ops, reverse ops, widened ops, and function-call min/max forms. Important local helper data is the set of inline min/max wrappers (`test_*_min_*`, `test_*_max_*`) plus the X4/X8/.../X128 body macros that unroll while-loops into repeated scalar/vector expressions.

## Control Flow
This header is a macro library, not a standalone test body. It defines canonical counted loops, reverse-operand forms, widened destination forms, and X128-style while-loop bodies that other `vf-*` sources instantiate to drive specific autovectorization decisions.

## Dependencies
No local quoted includes appear in this file. System headers used here: `stdint.h`

## Integration Points
This header is an integration hub for the `vf-1` through `vf-8` sources. Those files instantiate its macros under different floating-point types, cost settings, and fast-math modes to probe both positive and negative vectorization decisions.

## Risks
Main risks live in the consumers of this header: a macro bug here would systematically skew many `vf-*` tests at once. The heavy macro indirection also makes failures harder to localize because the reported function bodies are synthesized rather than handwritten.

## Test/Build Signals
Test mode is `compile`. No `dg-final` directives appear in this file; its role is to supply reusable definitions to other tests.
