# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bf16_reinterpret.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vreinterpret_bf16_s8, vbfdot_f32, vreinterpret_bf16_s16, vreinterpret_bf16_s32, vreinterpret_bf16_s64, ...`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vreinterpret_bf16_s8`, `vbfdot_f32`, `vreinterpret_bf16_s16`, `vreinterpret_bf16_s32`, `vreinterpret_bf16_s64`, `vreinterpret_bf16_u8`, `vreinterpret_bf16_u16`, `vreinterpret_bf16_u32`, `vreinterpret_bf16_u64`, `vreinterpret_bf16_p8`, .... Top-level wrappers/helpers: `test_vbfdot_f32_s8(float32x2_t r, int8x8_t a, int8x8_t b)`, `test_vbfdot_f32_s16(float32x2_t r, int16x4_t a, int16x4_t b)`, `test_vbfdot_f32_s32(float32x2_t r, int32x2_t a, int32x2_t b)`, `test_vbfdot_f32_s64(float32x2_t r, int64x1_t a, int64x1_t b)`, `test_vbfdot_f32_u8(float32x2_t r, uint8x8_t a, uint8x8_t b)`, `test_vbfdot_f32_u16(float32x2_t r, uint16x4_t a, uint16x4_t b)`, `test_vbfdot_f32_u32(float32x2_t r, uint32x2_t a, uint32x2_t b)`, `test_vbfdot_f32_u64(float32x2_t r, uint64x1_t a, uint64x1_t b)`, .... Important local data includes `_a`, `_b`.

## Control Flow
Execution is case-by-case through `test_vbfdot_f32_s8`, `test_vbfdot_f32_s16`, `test_vbfdot_f32_s32`, `test_vbfdot_f32_s64`, `test_vbfdot_f32_u8` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-require-effective-target`, `dg-add-options`, `dg-additional-options`, `dg-final`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-require-effective-target arm_v8_2a_bf16_neon_ok }`; `{ dg-add-options arm_v8_2a_bf16_neon }`; `{ dg-additional-options "-save-temps" }`; `{ dg-final { scan-assembler-times {bfdot\tv[0-9]+.2s, v[0-9]+.4h, v[0-9]+.4h} 14 } }`; `{ dg-final { scan-assembler-times {bfdot\tv[0-9]+.4s, v[0-9]+.8h, v[0-9]+.8h} 15 } }`; `{ dg-final { scan-assembler-times {add\tv[0-9]+.2s, v[0-9]+.2s, v[0-9]+.2s} 2 } }`; `{ dg-final { scan-assembler-times {add\tv[0-9]+.4h, v[0-9]+.4h, v[0-9]+.4h} 2 } }`; `{ dg-final { scan-assembler-times {add\tv[0-9]+.8b, v[0-9]+.8b, v[0-9]+.8b} 2 } }`; `{ dg-final { scan-assembler-times {add\tv[0-9]+.4s, v[0-9]+.4s, v[0-9]+.4s} 2 } }`; `{ dg-final { scan-assembler-times {add\tv[0-9]+.8h, v[0-9]+.8h, v[0-9]+.8h} 2 } }`; `{ dg-final { scan-assembler-times {add\tv[0-9]+.16b, v[0-9]+.16b, v[0-9]+.16b} 2 } }`; `{ dg-final { scan-assembler {fsub\tv[0-9]+.2s, v[0-9]+.2s, v[0-9]+.2s} } }`; `{ dg-final { scan-assembler {fsub\tv[0-9]+.4s, v[0-9]+.4s, v[0-9]+.4s} } }`; .... The main build signal is successful assembly under the requested target options. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
