# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/unary_za_slice_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svadd_za32_vg1x2` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svadd_za32_vg1x2`, `svadd_za64_vg1x2`. Key data shapes are `svbool_t`, `svint32_t`, `svint16x2_t`, `svint32x2_t`, `svint32x3_t`, `svint32x4_t`, `svint64x2_t`, `uint32_t`, `svuint32x2_t`, `svuint64x2_t`. Required SME/SVE attributes include `__arm_streaming`, `__arm_inout("za")`. Local test wrappers are `f1`, `f2`, `f3`, `f4`. Harness directives include `dg-do`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sme.h`. Target/option requirements: `+sme2`, `+sme-i16i64`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking. Because the file uses SME entry points, it also exercises function-type attributes such as streaming mode and ZA/ZT state in the front end.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for arity underflow diagnostics, arity overflow diagnostics, argument type/shape diagnostics, overload family rejection. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes. SME-state diagnostics depend on correct propagation of function attributes, which can change if header annotations are revised.

## Test/Build Signals
Build mode is `dg-do compile `. Primary pass criterion is emission of the annotated `dg-error` diagnostics: argument type/shape diagnostics (7), overload family rejection (4), arity underflow diagnostics (1), arity overflow diagnostics (1).
