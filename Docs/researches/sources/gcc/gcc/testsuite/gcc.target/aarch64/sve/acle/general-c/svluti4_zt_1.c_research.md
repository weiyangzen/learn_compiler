# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/svluti4_zt_1.c

## Purpose
Validates SME LUTv2 `svluti4_zt_*_x4` intrinsics that read from `zt0`, with emphasis on streaming-mode requirements, feature gating, argument count/type checking, return typing, and the fact that the `zt0` selector must be the constant `0`.

## Important APIs/Data Structures
Intrinsics under test: `svluti4_zt_s8_x4`, `svluti4_zt_u8_x4`.
Key SVE/SME data types: `svint8x4_t`, `svuint8x2_t`, `svuint8x4_t`.
Local entry points: `test_svluti4_zt_ok`, `test_svluti4_zt_not_streaming`, `test_svluti4_zt_streaming_compatible`, `test_svluti4_zt_arg_count_mismatch`, `test_svluti4_zt_arg_type_mismatch`, `test_svluti4_zt_ret_type_mismatch`, `test_svluti4_zt_zt0_not_immediate`, `test_svluti4_zt_zt0_not_in_range`, `test_svluti4_zt_feature_not_enabled`.
Header surface: `arm_sme.h`.

## Control Flow
The file is structured as many small functions, each isolating one rule: success in a correctly annotated streaming/`zt0` context, failure outside streaming mode, wrong arity, wrong `zt0` argument type, bad return assignment, non-ICE `zt0`, out-of-range `zt0`, and missing `sme-lutv2` support after a pragma reset.
The presence of multiple local functions is deliberate: different functions isolate feature gating, context requirements, or backend-only checks so that one failure mode does not mask another.

## Dependencies
Compilation depends on `arm_sme.h` for ACLE declarations and typedefs.
Source-level target selection is used via `#pragma GCC target ("+sve2,+sme2")`.
DejaGnu options further constrain the environment: `-std=c23`.
Function attributes are part of semantic validity here: `__arm_in ("zt0")`, `__arm_streaming`, `__arm_streaming_compatible`.

## Integration Points
It relies on C23 `static_assert`, `arm_sme.h`, the `__ARM_FEATURE_SME_LUTv2` macro, and function attributes `__arm_streaming`, `__arm_streaming_compatible`, and `__arm_in ("zt0")`.
Function-level SME attributes participate directly in overload legality, which makes this file a cross-check between front-end attribute analysis and intrinsic validation.

## Risks
This is a new-extension surface, so feature naming, attribute diagnostics, and even the accepted `zt0` contract are all sensitive to ongoing SME LUTv2 evolution.
Because expected diagnostics are written inline in comments, even harmless wording changes can require test maintenance.

## Test/Build Signals
DejaGnu action: compile.
Explicit options: -std=c23.
