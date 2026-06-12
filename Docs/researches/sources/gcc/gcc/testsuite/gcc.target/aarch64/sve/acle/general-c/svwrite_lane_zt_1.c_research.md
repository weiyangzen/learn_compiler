# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/svwrite_lane_zt_1.c

## Purpose
This compile-only ACLE conformance test stress-checks `svwrite_lane_zt_u8` and related overloads in C source form. The body combines accepted calls with deliberately invalid variants so GCC must enforce the exact signature, immediate, feature, or SME-state rules encoded by the ACLE headers and builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svwrite_lane_zt_u8`, `svwrite_lane_zt_s8`, `svwrite_lane_zt_u16`, `svwrite_lane_zt_s16`, `svwrite_lane_zt_u32`, `svwrite_lane_zt_s32`, `svwrite_lane_zt_u64`, `svwrite_lane_zt_s64`, `svwrite_lane_zt_bf16`, `svwrite_lane_zt_f16`, and 3 more. Key data shapes are `uint64_t`, `svuint8_t`, `svint8_t`, `svuint16_t`, `svint16_t`, `svuint32_t`, `svint32_t`, `svuint64_t`, `svint64_t`, `svbfloat16_t`, and 15 more. Required SME/SVE attributes include `__arm_streaming`, `__arm_out ("zt0")`, `__arm_inout ("zt0")`. Local test wrappers are `test_svwrite_lane_zt_explicit_ok`, `test_svwrite_lane_zt_inferred_ok`, `test_svwrite_lane_zt_explicit_error_not_streaming`, `test_svwrite_lane_zt_inferred_error_not_streaming`, `test_svwrite_lane_zt_explicit_error_arg_count_mismatch`, `test_svwrite_lane_zt_implicit_error_arg_count_mismatch`, `test_svwrite_lane_zt_explicit_error_arg_type_mismatch`, `test_svwrite_zt_inferred_error_arg_type_mismatch`, and 7 more. Harness directives include `dg-options`, `dg-do`.

## Control Flow
Each wrapper is a straight-line sequence of calls. Valid examples establish the accepted forms first, then neighboring statements exercise wrong arity, wrong vector category, tuple-shape mismatches, non-constant immediates, out-of-range immediates, or missing SME state so the front end emits the attached `dg-error` diagnostics at the exact call site.

## Dependencies
Header dependency: `arm_sme.h`. Target/option requirements: `+sve2,+sme-lutv2`, `+sve2,+sme2`, `-std=c23`. Compile-time feature probes via `static_assert`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
It integrates most directly with GCC's ACLE builtin declarations, overload resolver, argument checking, and SME state tracking. Because the file uses SME entry points, it also exercises function-type attributes such as streaming mode and ZA/ZT state in the front end.

## Risks
The file is brittle against wording changes in GCC diagnostics, especially for streaming-mode gating, arity underflow diagnostics, arity overflow diagnostics, front-end diagnostic matching. Immediate-range and constant-expression tests can fail after harmless front-end wording or range-format changes. SME-state diagnostics depend on correct propagation of function attributes, which can change if header annotations are revised.

## Test/Build Signals
Build mode is `dg-do compile `. Options/feature flags are pinned explicitly by the file directives. Primary pass criterion is emission of the annotated `dg-error` diagnostics: arity underflow diagnostics (50), front-end diagnostic matching (48), immediate-constant enforcement (48), streaming-mode gating (24).
