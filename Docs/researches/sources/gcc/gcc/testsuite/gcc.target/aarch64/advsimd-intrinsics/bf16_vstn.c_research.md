# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bf16_vstn.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vst1_bf16_x2, vst1q_bf16_x2, vst1_bf16_x3, vst1q_bf16_x3, vst1_bf16_x4, ...`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vst1_bf16_x2`, `vst1q_bf16_x2`, `vst1_bf16_x3`, `vst1q_bf16_x3`, `vst1_bf16_x4`, `vst1q_bf16_x4`, `vst1_lane_bf16`, `vst1q_lane_bf16`, `vst1_bf16`, `vst1q_bf16`, .... Top-level wrappers/helpers: `test_vst1_bf16_x2(bfloat16_t *ptr, bfloat16x4x2_t val)`, `test_vst1q_bf16_x2(bfloat16_t *ptr, bfloat16x8x2_t val)`, `test_vst1_bf16_x3(bfloat16_t *ptr, bfloat16x4x3_t val)`, `test_vst1q_bf16_x3(bfloat16_t *ptr, bfloat16x8x3_t val)`, `test_vst1_bf16_x4(bfloat16_t *ptr, bfloat16x4x4_t val)`, `test_vst1q_bf16_x4(bfloat16_t *ptr, bfloat16x8x4_t val)`, `test_vst1_lane_bf16(bfloat16_t *ptr, bfloat16x4_t val)`, `test_vst1q_lane_bf16(bfloat16_t *ptr, bfloat16x8_t val)`, ....

## Control Flow
Execution is case-by-case through `test_vst1_bf16_x2`, `test_vst1q_bf16_x2`, `test_vst1_bf16_x3`, `test_vst1q_bf16_x3`, `test_vst1_bf16_x4` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection. Where `main` exists, it usually just dispatches to one or more `exec_*` helpers and relies on check macros or `abort` for failure signaling.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-skip-if`, `dg-require-effective-target`, `dg-add-options`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. The LTO-focused variant also covers link-time integration, not just per-translation-unit expansion.

## Risks
Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } }`; `{ dg-require-effective-target arm_v8_2a_bf16_neon_ok }`; `{ dg-add-options arm_v8_2a_bf16_neon }`. The main build signal is successful assembly under the requested target options. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable.
