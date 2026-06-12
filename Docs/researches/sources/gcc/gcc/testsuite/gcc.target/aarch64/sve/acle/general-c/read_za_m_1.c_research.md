# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/read_za_m_1.c

## Purpose
Validates SME ZA horizontal read intrinsics `svread_hor_za*_m`, including streaming-mode requirements, `za` state requirements, destination typing, and tile/lane immediate ranges.

## Important APIs/Data Structures
Intrinsics under test: `svread_hor_za128_m`, `svread_hor_za16_m`, `svread_hor_za32_m`, `svread_hor_za64_m`, `svread_hor_za8_m`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint8_t`.
Local entry points: `f1`, `f2`, `f3`.
Header surface: `arm_sme.h`.

## Control Flow
Function `f1` is the large semantic matrix: it checks arity, destination vector class, predicate type, tile selector immediates, and the element-size-dependent row index ranges. Functions `f2` and `f3` then isolate the two runtime-context requirements: streaming mode and live ZA state.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.

## Dependencies
Compilation depends on `arm_sme.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv9-a+sme")`.
Function attributes are part of semantic validity here: `__arm_inout("za")`, `__arm_streaming`.

## Integration Points
This file links ACLE SME declarations from `arm_sme.h`, target pragma `arch=armv9-a+sme`, and GCC function attributes `__arm_streaming` plus `__arm_inout("za")`.
Function-level SME attributes participate directly in overload legality, which makes this file a cross-check between front-end attribute analysis and intrinsic validation.

## Risks
These intrinsics depend on both target features and function attributes, so failures can move between front-end attribute checking and built-in validation as SME support evolves.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
