# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bfcvt-compile.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vcvt_bf16_f32, vcvtq_low_bf16_f32, vcvtq_high_bf16_f32, vcvth_bf16_f32, vcvt_f32_bf16, ...`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vcvt_bf16_f32`, `vcvtq_low_bf16_f32`, `vcvtq_high_bf16_f32`, `vcvth_bf16_f32`, `vcvt_f32_bf16`, `vcvtq_low_f32_bf16`, `vcvtq_high_f32_bf16`, `vcvtah_f32_bf16`. Top-level wrappers/helpers: `test_bfcvtn(float32x4_t a)`, `test_bfcvtnq(float32x4_t a)`, `test_bfcvtnq2(bfloat16x8_t inactive, float32x4_t a)`, `test_bfcvt(float32_t a)`, `test_vcvt_f32_bf16(bfloat16x4_t a)`, `test_vcvtq_low_f32_bf16(bfloat16x8_t a)`, `test_vcvtq_high_f32_bf16(bfloat16x8_t a)`, `test_vcvtah_f32_bf16(bfloat16_t a)`.

## Control Flow
Execution is case-by-case through `test_bfcvtn`, `test_bfcvtnq`, `test_bfcvtnq2`, `test_bfcvt`, `test_vcvt_f32_bf16` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-require-effective-target`, `dg-add-options`, `dg-additional-options`, `dg-final`, `dg-skip-if`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface. The LTO-focused variant also covers link-time integration, not just per-translation-unit expansion.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-require-effective-target arm_v8_2a_bf16_neon_ok }`; `{ dg-add-options arm_v8_2a_bf16_neon }`; `{ dg-additional-options "-save-temps" }`; `{ dg-final { check-function-bodies "**" "" {-O[^0]} } }`; `{ dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } }`. The main build signal is successful assembly under the requested target options. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
