# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bfdot-2.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vbfdot_f32, vbfdotq_f32, vbfdot_lane_f32, vbfdotq_laneq_f32, vbfdot_laneq_f32, ...`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vbfdot_f32`, `vbfdotq_f32`, `vbfdot_lane_f32`, `vbfdotq_laneq_f32`, `vbfdot_laneq_f32`, `vbfdotq_lane_f32`. Top-level wrappers/helpers: `ufoo(float32x2_t r, bfloat16x4_t x, bfloat16x4_t y)`, `ufooq(float32x4_t r, bfloat16x8_t x, bfloat16x8_t y)`, `ufoo_lane(float32x2_t r, bfloat16x4_t x, bfloat16x4_t y)`, `ufooq_laneq(float32x4_t r, bfloat16x8_t x, bfloat16x8_t y)`, `ufoo_laneq(float32x2_t r, bfloat16x4_t x, bfloat16x8_t y)`, `ufooq_lane(float32x4_t r, bfloat16x8_t x, bfloat16x4_t y)`, `ufoo_untied(float32x4_t unused, float32x2_t r, bfloat16x4_t x, bfloat16x4_t y)`, `ufooq_lane_untied(float32x4_t unused, float32x4_t r, bfloat16x8_t x, bfloat16x4_t y)`.

## Control Flow
Execution is case-by-case through `ufoo`, `ufooq`, `ufoo_lane`, `ufooq_laneq`, `ufoo_laneq` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-require-effective-target`, `dg-add-options`, `dg-additional-options`, `dg-final`, `dg-skip-if`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface. The LTO-focused variant also covers link-time integration, not just per-translation-unit expansion.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-require-effective-target stdint_types_mbig_endian }`; `{ dg-require-effective-target arm_v8_2a_bf16_neon_ok }`; `{ dg-add-options arm_v8_2a_bf16_neon }`; `{ dg-additional-options "-mbig-endian --save-temps" }`; `{ dg-final { check-function-bodies "**" "" {-O[^0]} } }`; `{ dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } }`. The main build signal is successful assembly under the requested target options. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
