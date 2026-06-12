# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/lut_4.c

## Purpose
Checks arity, type checking, overload selection, and integer-constant-expression requirements for LUTI2/LUTI4 lane intrinsics under `armv9.2-a+sve2+lut`. It complements `lut_3.c` by focusing on signature validation rather than just range bounds.

## Important APIs/Data Structures
Intrinsics under test: `svluti2_lane`, `svluti2_lane_bf16`, `svluti2_lane_f16`, `svluti2_lane_s16`, `svluti2_lane_s8`, `svluti2_lane_u16`, `svluti2_lane_u8`, `svluti4_lane`, `svluti4_lane_bf16`, `svluti4_lane_f16`, ....
Key SVE/SME data types: `svbfloat16_t`, `svbfloat16x2_t`, `svbfloat16x3_t`, `svfloat16_t`, `svfloat16x3_t`, `svfloat32_t`, `svfloat32x2_t`, `svfloat64_t`, `svfloat64x2_t`, `svint16_t`, `svint16x3_t`, `svint32_t`, ....
Local entry points: `test`.
Header surface: `arm_sve.h`.

## Control Flow
The `test` function walks through too-few and too-many arguments, wrong vector element types, tuple mismatches, unsupported overloaded forms, and non-constant lane expressions. Valid calls are interleaved so the compiler must distinguish legal overloads from near-miss cases.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("arch=armv9.2-a+sve2+lut")`.

## Integration Points
The file exercises ACLE headers, GCC built-in registration for LUT intrinsics, overload resolution for generic names, and constant-expression validation for immediate operands.

## Risks
Because many diagnostics mention the exact overload that GCC selected or failed to select, any header refactor or overload-ranking change can require synchronized updates to expected text.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
