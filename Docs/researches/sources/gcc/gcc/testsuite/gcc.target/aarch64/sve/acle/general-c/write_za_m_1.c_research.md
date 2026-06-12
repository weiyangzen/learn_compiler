# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/write_za_m_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svwrite_ver_za8_m` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svwrite_ver_za8_m`, `svwrite_ver_za16_m`, `svwrite_ver_za32_m`, `svwrite_ver_za64_m`, `svwrite_ver_za128_m`. Key data shapes are `svbool_t`, `svint8_t`, `svint64_t`, `svuint8_t`, `svuint16_t`, `svfloat32_t`, `uint32_t`. Required SME/SVE attributes include `__arm_streaming`, `__arm_inout("za")`. Local test wrappers are `f1`, `f2`, `f3`. Harness directives include `dg-do`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sme.h`. Target/option requirements: `arch=armv9-a+sme`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking. Because the file uses SME entry points, it also exercises function-type attributes such as streaming mode and ZA/ZT state in the front end.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for arity underflow diagnostics, arity overflow diagnostics, immediate-constant enforcement, immediate-range enforcement. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes. SME-state diagnostics depend on correct propagation of function attributes, which can change if header annotations are revised.

## Test/Build Signals
Build mode is `dg-do compile `. Primary pass criterion is emission of the annotated `dg-error` diagnostics: immediate-range enforcement (12), argument type/shape diagnostics (3), overload family rejection (2), arity underflow diagnostics (1).
