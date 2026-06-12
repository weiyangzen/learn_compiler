# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/ternary_mfloat8_opt_n_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svmlalb_fpm` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svmlalb_fpm`, `svmlalt_fpm`, `svmlallbb_fpm`, `svmlallbt_fpm`, `svmlalltb_fpm`, `svmlalltt_fpm`. Key data shapes are `svfloat16_t`, `svmfloat8_t`, `svbool_t`, `svuint8_t`, `svuint16_t`, `svint32_t`, `svbfloat16_t`, `svfloat32_t`, `svfloat64_t`, `uint64_t`. Local test wrappers are `test`. Harness directives include `dg-do`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `arch=armv8.2-a+sve2+fp8fma`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for arity underflow diagnostics, arity overflow diagnostics, overload family rejection, argument type/shape diagnostics. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes.

## Test/Build Signals
Build mode is `dg-do compile `. Primary pass criterion is emission of the annotated `dg-error` diagnostics: arity underflow diagnostics (10), overload family rejection (10), argument type/shape diagnostics (10), arity overflow diagnostics (2).
