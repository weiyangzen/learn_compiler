# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/ternary_mfloat8_lane_group_selection_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svdot_lane_fpm` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svdot_lane_fpm`. Key data shapes are `svfloat16_t`, `svmfloat8_t`, `svbool_t`, `svuint8_t`, `svuint16_t`, `svint32_t`, `svbfloat16_t`, `svfloat32_t`, `svfloat64_t`. Required SME/SVE attributes include `__arm_streaming`. Local test wrappers are `f1`. Harness directives include `dg-do`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `arch=armv8.2-a+ssve-fp8fma+ssve-fp8dot4+ssve-fp8dot2`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for immediate-range enforcement, arity underflow diagnostics, arity overflow diagnostics, argument type/shape diagnostics. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes.

## Test/Build Signals
Build mode is `dg-do compile `. Primary pass criterion is emission of the annotated `dg-error` diagnostics: arity underflow diagnostics (7), argument type/shape diagnostics (6), immediate-range enforcement (4), arity overflow diagnostics (4).
