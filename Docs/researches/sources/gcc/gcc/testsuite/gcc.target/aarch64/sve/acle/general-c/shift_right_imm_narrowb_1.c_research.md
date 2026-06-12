# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/shift_right_imm_narrowb_1.c

## Purpose
Checks the bottom-half narrowing right-shift intrinsic `svshrnb` for legal source types, ICE requirements, and per-width shift ranges.

## Important APIs/Data Structures
Intrinsics under test: `svshrnb`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The test validates bad arity, bad source widths, predicate misuse, unsupported 8-bit and float forms, and legal/illegal immediates for narrowing 16->8, 32->16, and 64->32 paths.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`.

## Integration Points
This targets an SVE2 narrowing intrinsic whose legal source widths are tightly constrained by destination size.

## Risks
Since narrowing intrinsics often share code paths, a change in overload error priority can alter which mismatch is reported first.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
