# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/amin_1.c

## Purpose
This AArch64 SVE code-generation test validates that `svamin_x` lowers to the expected predicate or vector instruction sequence at `-O2`. The source wrappers are intentionally tiny so the testsuite can match exact backend output rather than higher-level behavior.

## Important APIs/Data Structures
Primary ACLE entry points are `svamin_x`, `svptrue_b8`. Key data shapes are `svfloat32_t`. Required SME/SVE attributes include `__arm_streaming`. Local test wrappers are `foo`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `+nosme2+sve2+faminmax+sme`.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for ISA feature gating.

## Test/Build Signals
Primary pass criterion is emission of the annotated `dg-error` diagnostics: ISA feature gating (1).
