# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/shift_left_imm_to_uint_2.c

## Purpose
Adds typed-wrapper coverage for `svqshlu_n_*_x` immediate forms.

## Important APIs/Data Structures
Intrinsics under test: `svqshlu_n_s16_x`, `svqshlu_n_s32_x`, `svqshlu_n_s64_x`, `svqshlu_n_s8_x`.
Key SVE/SME data types: `svbool_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` drives the typed intrinsics through non-ICE arguments and element-width-dependent range bounds while keeping representative valid calls for each width.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`.
DejaGnu options further constrain the environment: `-std=c99 -Wall -Wextra`.

## Integration Points
This ensures the typed `_n_` wrappers preserve the generic constant and range semantics.

## Risks
Typed-wrapper diagnostic wording can drift independently of the generic intrinsic.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99 -Wall -Wextra.
