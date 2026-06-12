# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bfcvt-nosimd.c

## Purpose
Exercises negative or feature-gating diagnostics around `vcvth_bf16_f32`, ensuring GCC rejects unsupported ISA combinations, unavailable ACLE entry points, or invalid intrinsic forms.

## Important APIs/Data Structures
Primary intrinsic surface: `vcvth_bf16_f32`. Top-level wrappers/helpers: `test_bfcvt(float32_t a)`.

## Control Flow
Runtime flow is intentionally minimal: the translation unit reaches the guarded intrinsic or invalid usage quickly so compilation triggers the expected diagnostic before any meaningful execution path exists.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-skip-if`, `dg-require-effective-target`, `dg-additional-options`, `dg-final`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface. The LTO-focused variant also covers link-time integration, not just per-translation-unit expansion.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Negative coverage depends on stable diagnostic timing and wording; moving a gate between parser, semantic analysis, and expansion can invalidate the expected failure mode. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } }`; `{ dg-require-effective-target aarch64_asm_bf16_ok }`; `{ dg-additional-options "-save-temps -march=armv8.2-a+bf16+nosimd" }`; `{ dg-final { check-function-bodies "**" "" {-O[^0]} } }`. The main build signal is successful assembly under the requested target options. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
