# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/ternary_qq_or_011_lane_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svdot_lane` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svdot_lane`. Key data shapes are `svbool_t`, `svint8_t`, `svuint8_t`, `svint16_t`, `svuint16_t`, `svint32_t`, `svuint32_t`, `svint64_t`, `svuint64_t`, `svfloat16_t`, and 1 more. Required SME/SVE attributes include `__arm_streaming`. Local test wrappers are `f1`. Harness directives include `dg-do`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `+sme2`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for argument type/shape diagnostics, overload family rejection, immediate-constant enforcement, immediate-range enforcement. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes.

## Test/Build Signals
Build mode is `dg-do compile `. Primary pass criterion is emission of the annotated `dg-error` diagnostics: immediate-range enforcement (6), immediate-constant enforcement (3), argument type/shape diagnostics (2), overload family rejection (1).
