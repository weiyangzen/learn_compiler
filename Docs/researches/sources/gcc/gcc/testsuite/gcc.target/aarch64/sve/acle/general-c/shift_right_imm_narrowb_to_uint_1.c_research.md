# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/shift_right_imm_narrowb_to_uint_1.c

## Purpose
Validates signed-to-unsigned bottom-half narrowing via `svqshrunb`.

## Important APIs/Data Structures
Intrinsics under test: `svqshrunb`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The file mirrors `svshrnb` structure but adds the unsigned-result contract, ensuring only signed wider inputs are accepted and that shift ranges remain width-dependent.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`.

## Integration Points
This covers a saturating narrowing intrinsic whose source signedness is part of overload legality.

## Risks
The test can fail if GCC changes the exact diagnostic used for “expects a vector of unsigned integers” or similar signedness constraints.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
