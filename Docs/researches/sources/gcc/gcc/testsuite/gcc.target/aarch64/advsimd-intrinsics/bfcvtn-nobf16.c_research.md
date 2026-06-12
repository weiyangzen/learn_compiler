# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bfcvtn-nobf16.c

## Purpose
Exercises negative or feature-gating diagnostics around `vcvt_bf16_f32`, ensuring GCC rejects unsupported ISA combinations, unavailable ACLE entry points, or invalid intrinsic forms.

## Important APIs/Data Structures
Primary intrinsic surface: `vcvt_bf16_f32`. Top-level wrappers/helpers: `test_bfcvtn(float32x4_t a)`.

## Control Flow
Runtime flow is intentionally minimal: the translation unit reaches the guarded intrinsic or invalid usage quickly so compilation triggers the expected diagnostic before any meaningful execution path exists.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-additional-options`, `dg-error`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable.

## Risks
Negative coverage depends on stable diagnostic timing and wording; moving a gate between parser, semantic analysis, and expansion can invalidate the expected failure mode. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-additional-options "-march=armv8.2-a+nobf16" }`; `{ dg-error "inlining failed .* 'vcvt_bf16_f32" "" { target *-*-* } 0 }`. The main build signal is successful assembly under the requested target options.
