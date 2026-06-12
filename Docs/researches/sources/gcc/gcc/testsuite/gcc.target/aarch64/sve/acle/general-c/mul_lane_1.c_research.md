# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/mul_lane_1.c

## Purpose
Checks which element sizes are legal for `svmul_lane` under SVE2 versus baseline SVE. The file establishes that 8-bit lane multiply forms do not exist, while 16-bit-and-up forms depend on SVE2.

## Important APIs/Data Structures
Intrinsics under test: `svmul_lane`.
Key SVE/SME data types: `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f2`, `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Two functions are compiled under different target pragmas. `f2` verifies the allowed SVE2 forms and rejects nonexistent 8-bit overloads, while `f1` re-runs the key cases under baseline SVE to prove that the 16-bit form becomes a feature error.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`, `#pragma GCC target ("arch=armv8-a+sve")`.

## Integration Points
This test combines target pragma switching, generic overload resolution, and per-overload feature predicates in `arm_sve.h`.

## Risks
If the ACLE surface grows new 8-bit forms or if the feature gate for lane multiply moves, the expectations here would become stale.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
The source relies on inline `dg-error`/`dg-warning` annotations, so compile-time diagnostics are the primary pass/fail signal.
