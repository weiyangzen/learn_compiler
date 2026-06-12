# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/debug_3.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svint8x2_t, svuint8x2_t, svint16x2_t and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svint8x2_t, svuint8x2_t, svint16x2_t, svuint16x2_t, svfloat16x2_t, svint32x2_t, svuint32x2_t, svfloat32x2_t, svint64x2_t, svuint64x2_t, and related overloads.
- Functions under test: f2_s8, f2_u8, f2_s16, f2_u16, f2_f16, f2_s32, f2_u32, f2_f32, plus additional variants.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-options "-g".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.

## Risks
- The main risk surface is GCC backend or ACLE evolution changing lowering details that this targeted regression test assumes.

## Test/Build Signals
- Build flags: `-g`.
