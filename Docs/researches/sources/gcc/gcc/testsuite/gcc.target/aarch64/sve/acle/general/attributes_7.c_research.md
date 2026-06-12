# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/attributes_7.c

## Purpose
This attribute-focused compile test validates one narrow slice of the SVE ACLE feature-macro and fixed-length type contract. It is primarily a preprocessor or type-system probe rather than a runtime algorithm test.

## Important APIs/Data Structures
Key data shapes are `svint8_t`, `svint16_t`, `svuint8_t`, `svbool_t`, `int8_t`, `int16_t`, `uint8_t`, `svint32x2_t`, `svcount_t`. Local test wrappers are `f`, `g`. Harness directives include `dg-options`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `-msve-vector-bits=256 -W -Wall`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for front-end diagnostic matching.

## Test/Build Signals
Options/feature flags are pinned explicitly by the file directives. Primary pass criterion is emission of the annotated `dg-error` diagnostics: front-end diagnostic matching (75).
