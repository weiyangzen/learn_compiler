# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/ternary_intq_uintq_lane_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svsudot_lane` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svsudot_lane`. Key data shapes are `svbool_t`, `svint8_t`, `svuint8_t`, `svint16_t`, `svuint16_t`, `svint32_t`, `svuint32_t`, `svint64_t`, `svuint64_t`, `svfloat32_t`. Local test wrappers are `f1`. Harness directives include `dg-do`, `dg-additional-options`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `-march=armv8.6-a+sve+i8mm`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for arity underflow diagnostics, arity overflow diagnostics, argument type/shape diagnostics, overload family rejection. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes.

## Test/Build Signals
Build mode is `dg-do compile `. Options/feature flags are pinned explicitly by the file directives. Primary pass criterion is emission of the annotated `dg-error` diagnostics: argument type/shape diagnostics (6), overload family rejection (4), immediate-range enforcement (2), arity underflow diagnostics (1).
