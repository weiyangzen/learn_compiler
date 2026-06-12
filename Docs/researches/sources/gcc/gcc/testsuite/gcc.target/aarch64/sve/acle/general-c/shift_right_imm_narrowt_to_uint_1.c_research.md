# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/shift_right_imm_narrowt_to_uint_1.c

## Purpose
Validates top-half narrowing from signed wider inputs into unsigned narrower destinations via `svqshrunt`.

## Important APIs/Data Structures
Intrinsics under test: `svqshrunt`.
Key SVE/SME data types: `svbool_t`, `svfloat32_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The function checks destination unsignedness, source signedness, bad operand widths, ICE constraints, and the allowed shift range for each narrowing width pair.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`.

## Integration Points
This is the unsigned-result counterpart to `svshrnt`, stressing signed/unsigned pairing logic in the overload resolver.

## Risks
Signedness wording and pair-selection diagnostics can shift as overload implementations evolve.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
