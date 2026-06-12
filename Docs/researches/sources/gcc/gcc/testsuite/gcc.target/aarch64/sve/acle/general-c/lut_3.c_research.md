# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/lut_3.c

## Purpose
Validates immediate-range diagnostics for LUTI2/LUTI4 lane ACLE intrinsics after the `lut` extension is enabled. The test stresses both typed spellings and the overloaded `svluti*_lane` front-end entry points with signed, unsigned, FP16, BF16, and tuple operands.

## Important APIs/Data Structures
Intrinsics under test: `svluti2_lane`, `svluti2_lane_bf16`, `svluti2_lane_f16`, `svluti2_lane_s16`, `svluti2_lane_s8`, `svluti2_lane_u16`, `svluti2_lane_u8`, `svluti4_lane`, `svluti4_lane_bf16`, `svluti4_lane_bf16_x2`, ....
Key SVE/SME data types: `svbfloat16_t`, `svbfloat16x2_t`, `svfloat16_t`, `svfloat16x2_t`, `svint16_t`, `svint16x2_t`, `svint8_t`, `svint8x2_t`, `svuint16_t`, `svuint16x2_t`, `svuint8_t`, `svuint8x2_t`.
Local entry points: `test`.
Header surface: `arm_sve.h`.

## Control Flow
A single `test` function issues many intrinsic calls with intentionally out-of-range lane immediates such as `-1`, `4`, or `8`. Successful coverage comes from GCC rejecting each call with the lane range that matches the operand element width or tuple width.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv9.2-a+sve2+lut")`.

## Integration Points
This file sits at the ACLE semantic-checking boundary: the parser accepts the intrinsic names, the overload resolver picks the concrete form, and the diagnostic layer computes the legal lane set from the chosen overload.

## Risks
This test is brittle to diagnostic wording and to any change in lane-range policy for the LUT extension. If overload selection changes before range checking, the emitted error text can shift even when the compiler is functionally correct.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
