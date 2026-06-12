# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/shift_left_imm_long_1.c

## Purpose
Validates immediate left-shift-long intrinsic `svshllb` across source widths, including constant-expression requirements, width-dependent ranges, and unsupported source classes.

## Important APIs/Data Structures
Intrinsics under test: `svshllb`.
Key SVE/SME data types: `svbool_t`, `svfloat16_t`, `svfloat32_t`, `svfloat64_t`, `svint16_t`, `svint32_t`, `svint64_t`, `svint8_t`, `svuint16_t`, `svuint32_t`, `svuint64_t`, `svuint8_t`.
Local entry points: `f1`.
Header surface: `arm_sve.h`.

## Control Flow
Function `f1` drives the same intrinsic over 8->16, 16->32, and 32->64 widening paths, mixing valid shifts with negative, oversized, floating-literal, and non-ICE arguments. It ends by proving that 64-bit integers, predicates, and floating vectors have no overload.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv8.2-a+sve2")`.
DejaGnu options further constrain the environment: `-std=c99 -Wall -Wextra`.

## Integration Points
The file relies on SVE2 being enabled via pragma and on ACLE overload logic that derives the allowed shift range from the source element width.

## Risks
Immediate-range diagnostics are easy to destabilize if constant folding changes or if GCC starts normalizing floating constants differently before range checking.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c99 -Wall -Wextra.
