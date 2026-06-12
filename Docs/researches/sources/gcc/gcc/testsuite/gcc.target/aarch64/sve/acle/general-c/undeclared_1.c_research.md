# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/undeclared_1.c

## Purpose
This compile-only negative test checks how GCC diagnoses unresolved identifiers and impossible overload matches when SVE/SME types are involved. It uses ACLE-looking call sites to make sure undeclared-function fallback does not silently accept vector or tuple values.

## Important APIs/Data Structures
Key data shapes are `svint8_t`, `svuint16_t`, `svfloat32_t`, `svint16x2_t`, `svuint32x3_t`, `svfloat64x4_t`, `svbool_t`. Local test wrappers are `f`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for undeclared-function fallback typing.

## Test/Build Signals
Primary pass criterion is emission of the annotated `dg-error` diagnostics: undeclared-function fallback typing (7).
