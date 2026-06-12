# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/shift_right_imm_narrowxn_1.c

## Purpose
Checks SME2 tuple narrowing intrinsics `svqrshr_*` on x2/x4 tuple vectors under streaming mode, including tuple-shape legality and immediate ranges.

## Important APIs/Data Structures
Intrinsics under test: `svqrshr_s16`, `svqrshr_s8`, `svqrshr_u16`, `svqrshr_u8`.
Key SVE/SME data types: `svboolx2_t`, `svfloat32x2_t`, `svint16x2_t`, `svint16x4_t`, `svint32x2_t`, `svint32x4_t`, `svint64x2_t`, `svint64x4_t`, `svint8x2_t`, `svint8x4_t`, `svuint16x2_t`, `svuint16x4_t`, ....
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` sends many tuple kinds through `svqrshr_u8`, `svqrshr_s8`, `svqrshr_u16`, and `svqrshr_s16`, proving exactly which x2/x4 source tuple shapes are accepted for each destination element width. It also validates constant-expression rules and the shift ranges derived from the source width.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("+sme2")`.
Function attributes are part of semantic validity here: `__arm_streaming`.

## Integration Points
This test combines SME2 tuple types (`svint32x4_t`, `svuint64x4_t`, etc.), the `__arm_streaming` calling context, and the new tuple narrowing built-ins.
Function-level SME attributes participate directly in overload legality, which makes this file a cross-check between front-end attribute analysis and intrinsic validation.

## Risks
Tuple intrinsic APIs are comparatively new, so both supported tuple-shape sets and diagnostic ordering may still be volatile.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
