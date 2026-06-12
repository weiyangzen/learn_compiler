# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bf16_vldN_lane_2.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vld2_lane_bf16, vld2q_lane_bf16, vld3_lane_bf16, vld3q_lane_bf16, vld4_lane_bf16, ...`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vld2_lane_bf16`, `vld2q_lane_bf16`, `vld3_lane_bf16`, `vld3q_lane_bf16`, `vld4_lane_bf16`, `vld4q_lane_bf16`. Top-level wrappers/helpers: `test_vld2_lane_bf16(const bfloat16_t *ptr, bfloat16x4x2_t b)`, `test_vld2q_lane_bf16(const bfloat16_t *ptr, bfloat16x8x2_t b)`, `test_vld3_lane_bf16(const bfloat16_t *ptr, bfloat16x4x3_t b)`, `test_vld3q_lane_bf16(const bfloat16_t *ptr, bfloat16x8x3_t b)`, `test_vld4_lane_bf16(const bfloat16_t *ptr, bfloat16x4x4_t b)`, `test_vld4q_lane_bf16(const bfloat16_t *ptr, bfloat16x8x4_t b)`.

## Control Flow
Execution is case-by-case through `test_vld2_lane_bf16`, `test_vld2q_lane_bf16`, `test_vld3_lane_bf16`, `test_vld3q_lane_bf16`, `test_vld4_lane_bf16` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-require-effective-target`, `dg-add-options`, `dg-additional-options`, `dg-final`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-require-effective-target arm_v8_2a_bf16_neon_ok }`; `{ dg-add-options arm_v8_2a_bf16_neon }`; `{ dg-additional-options "-O2 --save-temps" }`; `{ dg-final { scan-assembler-times "ld2\\t{v\[0-9\]+.h - v\[0-9\]+.h}\\\[2\\\], \\\[x0\\\]" 2 } }`; `{ dg-final { scan-assembler-times "ld3\t{v\[0-9\]+.h - v\[0-9\]+.h}\\\[2\\\], \\\[x0\\\]" 2 } }`; `{ dg-final { scan-assembler-times "ld4\t{v\[0-9\]+.h - v\[0-9\]+.h}\\\[2\\\], \\\[x0\\\]" 2 } }`. The main build signal is successful assembly under the requested target options. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
