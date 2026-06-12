# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/unary_convertxn_narrowt_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svcvtnt_mf8_fpm` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svcvtnt_mf8_fpm`. Key data shapes are `svmfloat8_t`, `svfloat32x2_t`, `svfloat16x2_t`, `svfloat16x4_t`, `svfloat32x3_t`, `svfloat32x4_t`, `svbool_t`, `svint8_t`, `svint32x2_t`, `uint64_t`. Required SME/SVE attributes include `__arm_streaming`. Local test wrappers are `test`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `+sme2+fp8`.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for arity underflow diagnostics, overload family rejection, argument type/shape diagnostics.

## Test/Build Signals
Primary pass criterion is emission of the annotated `dg-error` diagnostics: arity underflow diagnostics (10), overload family rejection (7), argument type/shape diagnostics (3).
