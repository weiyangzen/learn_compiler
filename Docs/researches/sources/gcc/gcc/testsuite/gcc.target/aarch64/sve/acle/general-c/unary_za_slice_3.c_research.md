# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/unary_za_slice_3.c

## Purpose
This compile-only ACLE conformance test stress-checks `svadd_za64_vg1x2` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svadd_za64_vg1x2`. Key data shapes are `svint32x2_t`, `svuint32x2_t`, `svint64x2_t`, `svuint64x2_t`. Required SME/SVE attributes include `__arm_streaming`, `__arm_inout("za")`. Local test wrappers are `f1`. Harness directives include `dg-do`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sme.h`. Target/option requirements: `arch=armv9-a+sme2+nosme-i16i64`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking. Because the file uses SME entry points, it also exercises function-type attributes such as streaming mode and ZA/ZT state in the front end.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for overload family rejection, ISA feature gating.

## Test/Build Signals
Build mode is `dg-do compile `. Primary pass criterion is emission of the annotated `dg-error` diagnostics: overload family rejection (2), ISA feature gating (1).
