# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/ternary_shift_right_imm_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svsra` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svsra`. Key data shapes are `svbool_t`, `svuint8_t`, `svint8_t`, `svint16_t`, `svint32_t`, `svint64_t`. Local test wrappers are `f1`. Harness directives include `dg-do`, `dg-additional-options`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `arch=armv8.2-a+sve2`, `-std=c99 -Wall -Wextra`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for overload family rejection, argument type/shape diagnostics, immediate-constant enforcement, immediate-range enforcement. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes.

## Test/Build Signals
Build mode is `dg-do compile `. Options/feature flags are pinned explicitly by the file directives. Primary pass criterion is emission of the annotated `dg-error` diagnostics: immediate-range enforcement (10), argument type/shape diagnostics (5), immediate-constant enforcement (2), overload family rejection (1).
