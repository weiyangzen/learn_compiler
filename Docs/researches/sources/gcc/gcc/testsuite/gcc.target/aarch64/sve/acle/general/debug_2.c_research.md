# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/debug_2.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svbool_t, svptrue_b32, svint8_t and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svbool_t, svptrue_b32, svint8_t, svdup_s8, svuint8_t, svdup_u8, svint16_t, svdup_s16, svuint16_t, svdup_u16, and related overloads.
- Functions under test: f_b, f_s8, f_u8, f_s16, f_u16, f_f16, f_s32, f_u32, plus additional variants.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-options "-g".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.

## Risks
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.

## Test/Build Signals
- Build flags: `-g`.
