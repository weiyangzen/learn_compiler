# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/unary_convert_2.c

## Purpose
This compile-only ACLE conformance test stress-checks `svcvt_f64_m` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svcvt_f64_m`, `svcvt_f32_m`, `svcvt_f16_m`, `svcvt_s64_m`, `svcvt_s32_m`, `svcvt_s16_m`, `svcvt_u64_m`, `svcvt_u32_m`, `svcvt_u16_m`. Key data shapes are `svbool_t`, `svint8_t`, `svuint8_t`, `svint16_t`, `svuint16_t`, `svint32_t`, `svuint32_t`, `svint64_t`, `svuint64_t`, `svfloat16_t`, and 2 more. Local test wrappers are `test`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for arity underflow diagnostics, arity overflow diagnostics, argument type/shape diagnostics, overload family rejection. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes.

## Test/Build Signals
Primary pass criterion is emission of the annotated `dg-error` diagnostics: overload family rejection (17), argument type/shape diagnostics (5), arity underflow diagnostics (1), arity overflow diagnostics (1).
