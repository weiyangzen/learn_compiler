# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bfdot-3.c

## Purpose
Exercises negative or feature-gating diagnostics around `vbfdot_lane_f32, vbfdotq_laneq_f32, vbfdot_laneq_f32, vbfdotq_lane_f32`, ensuring GCC rejects unsupported ISA combinations, unavailable ACLE entry points, or invalid intrinsic forms.

## Important APIs/Data Structures
Primary intrinsic surface: `vbfdot_lane_f32`, `vbfdotq_laneq_f32`, `vbfdot_laneq_f32`, `vbfdotq_lane_f32`. Top-level wrappers/helpers: `ufoo_lane(float32x2_t r, bfloat16x4_t x, bfloat16x4_t y)`, `ufooq_laneq(float32x4_t r, bfloat16x8_t x, bfloat16x8_t y)`, `ufoo_laneq(float32x2_t r, bfloat16x4_t x, bfloat16x8_t y)`, `ufooq_lane(float32x4_t r, bfloat16x8_t x, bfloat16x4_t y)`.

## Control Flow
Runtime flow is intentionally minimal: the translation unit reaches the guarded intrinsic or invalid usage quickly so compilation triggers the expected diagnostic before any meaningful execution path exists.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-skip-if`, `dg-require-effective-target`, `dg-add-options`, `dg-additional-options`, `dg-error`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. The LTO-focused variant also covers link-time integration, not just per-translation-unit expansion.

## Risks
Negative coverage depends on stable diagnostic timing and wording; moving a gate between parser, semantic analysis, and expansion can invalidate the expected failure mode. Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } }`; `{ dg-require-effective-target arm_v8_2a_bf16_neon_ok }`; `{ dg-add-options arm_v8_2a_bf16_neon }`; `{ dg-additional-options "--save-temps" }`; `{ dg-error {lane -1 out of range 0 - 1} "" { target *-*-* } 0 }`; `{ dg-error {lane -1 out of range 0 - 3} "" { target *-*-* } 0 }`; `{ dg-error {lane 4 out of range 0 - 3} "" { target *-*-* } 0 }`; `{ dg-error {lane 2 out of range 0 - 1} "" { target *-*-* } 0 }`. The main build signal is successful assembly under the requested target options. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable.
