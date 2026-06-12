# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/shift_right_imm_2.c

## Purpose
Validates the typed `svasrd_n_*_x` wrappers.

## Important APIs/Data Structures
Intrinsics under test: `svasrd_n_s16_x`, `svasrd_n_s32_x`, `svasrd_n_s64_x`, `svasrd_n_s8_x`.
Key SVE/SME data types: `svbool_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
The single function repeats the generic right-shift checks with typed intrinsics for all signed widths.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99 -Wall -Wextra`.

## Integration Points
This is wrapper-specific coverage for the immediate-form declarations.

## Risks
Same constant-folding sensitivity as `shift_right_imm_1.c`, plus wrapper-diagnostic drift.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99 -Wall -Wextra.
