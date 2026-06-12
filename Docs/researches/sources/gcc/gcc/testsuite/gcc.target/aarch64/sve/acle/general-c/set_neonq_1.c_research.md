# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/set_neonq_1.c

## Purpose
Exercises the NEON/SVE bridge intrinsic `svset_neonq`, which overwrites the low 128-bit NEON-sized slice of an SVE vector from a NEON Q register.

## Important APIs/Data Structures
Intrinsics under test: `svset_neonq`.
Key SVE/SME data types: `bfloat16x8_t`, `float64x2_t`, `int64x2_t`, `int8x16_t`, `int8x8_t`, `svbfloat16_t`, `svbool_t`, `svint64_t`, `svint8_t`, `svint8x2_t`.
Local entry points: `f1`.
Header surface: `arm_neon_sve_bridge.h`.

## Control Flow
The test first includes valid `s8`, `s64`, and BF16 bridge uses, then injects missing/extra arguments, wrong SVE destination types, wrong NEON source widths, tuple misuse, and invalid result assignments.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_neon_sve_bridge.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-march=armv8.2-a+sve -std=c99 -Wall -Wextra`.

## Integration Points
It depends on `arm_neon_sve_bridge.h` rather than plain `arm_sve.h`, so it also checks that bridge-specific overloads are wired into GCC for `-march=armv8.2-a+sve`.

## Risks
Bridge intrinsics are especially sensitive to exact typedef names for NEON vector types and to how GCC phrases “expects a 128 bit NEON vector type”.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -march=armv8.2-a+sve -std=c99 -Wall -Wextra.
