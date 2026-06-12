# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/ternary_intq_uintq_opt_n_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svsudot_s32` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svsudot_s32`, `svsudot`. Key data shapes are `svuint32_t`, `svint32_t`, `svuint8_t`, `svint8_t`, `svbool_t`, `svfloat32_t`. Local test wrappers are `f1`, `f2`. Harness directives include `dg-do`, `dg-additional-options`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `-march=armv8.6-a+sve+i8mm`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for arity underflow diagnostics, arity overflow diagnostics, front-end diagnostic matching, argument type/shape diagnostics. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes.

## Test/Build Signals
Build mode is `dg-do compile `. Options/feature flags are pinned explicitly by the file directives. Primary pass criterion is emission of the annotated `dg-error` diagnostics: front-end diagnostic matching (6), argument type/shape diagnostics (5), overload family rejection (3), arity underflow diagnostics (2).
