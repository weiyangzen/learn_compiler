# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/unary_narrowt_to_uint_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svqxtunt` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svqxtunt`. Key data shapes are `svbool_t`, `svint8_t`, `svuint8_t`, `svint16_t`, `svuint16_t`, `svint32_t`, `svuint32_t`, `svint64_t`, `svuint64_t`, `svfloat16_t`, and 1 more. Local test wrappers are `f1`. Harness directives include `dg-do`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `arch=armv8.2-a+sve2`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for arity underflow diagnostics, arity overflow diagnostics, overload family rejection, argument type/shape diagnostics. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes.

## Test/Build Signals
Build mode is `dg-do compile `. Primary pass criterion is emission of the annotated `dg-error` diagnostics: overload family rejection (7), argument type/shape diagnostics (5), arity underflow diagnostics (1), arity overflow diagnostics (1).
