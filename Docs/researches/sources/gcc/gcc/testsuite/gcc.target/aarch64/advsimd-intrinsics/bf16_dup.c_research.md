# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/bf16_dup.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vcreate_bf16, vbfdot_f32, vset_lane_bf16, vsetq_lane_bf16, vdup_test, ...`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vcreate_bf16`, `vbfdot_f32`, `vset_lane_bf16`, `vsetq_lane_bf16`, `vdup_test`, `vdup_n_bf16`, `vdupq_test`, `vdupq_n_bf16`, `vdupq_lane_bf16`, `vget_lane_bf16`, .... Top-level wrappers/helpers: `test_vcreate(float32x2_t r, uint64_t a, uint64_t b)`, `test_vset_lane_bf16(bfloat16_t a, bfloat16x4_t b)`, `test_vsetq_lane_bf16(bfloat16_t a, bfloat16x8_t b)`, `vdup_test(bfloat16_t a)`, `vdupq_test(bfloat16_t a)`, `test_vdupq_lane_bf16(bfloat16x4_t a)`, `test_vget_lane_bf16(bfloat16x4_t a)`, `test_vdup_lane_bf16(bfloat16x4_t a)`, .... Important local data includes `_a`, `_b`.

## Control Flow
Execution is case-by-case through `test_vcreate`, `test_vset_lane_bf16`, `test_vsetq_lane_bf16`, `vdup_test`, `vdupq_test` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-skip-if`, `dg-require-effective-target`, `dg-add-options`, `dg-additional-options`, `dg-final`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble { target { aarch64*-*-* } } }`; `{ dg-skip-if "no optimizations" { *-*-* } { "-O0" } { "" } }`; `{ dg-require-effective-target arm_v8_2a_bf16_neon_ok }`; `{ dg-add-options arm_v8_2a_bf16_neon }`; `{ dg-additional-options "-save-temps" }`; `{ dg-final { scan-assembler {bfdot\tv[0-9]+.2s, v[0-9]+.4h, v[0-9]+.4h} } }`; `{ dg-final { scan-assembler-times "ins\\t" 2 } }`; `{ dg-final { scan-assembler "dup\\tv\[0-9\]+\.4h, v\[0-9\]+.h\\\[0\\\]" } }`; `{ dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.8h, v\[0-9\]+.h\\\[0\\\]" 2 } }`; `{ dg-final { scan-assembler-times "dup\\th\[0-9\]+, v\[0-9\]+\.h\\\[1\\\]" 2 } }`; `{ dg-final { scan-assembler "dup\\tv\[0-9\]+\.4h, v\[0-9\]+\.h\\\[1\\\]" } }`; `{ dg-final { scan-assembler "dup\\tv\[0-9\]+\.8h, v\[0-9\]+\.h\\\[7\\\]" } }`; `{ dg-final { scan-assembler "dup\\tv\[0-9\]+\.8h, v\[0-9\]+\.h\\\[5\\\]" } }`; `{ dg-final { scan-assembler "dup\\th\[0-9\]+, v\[0-9\]+\.h\\\[3\\\]" } }`; .... The main build signal is successful assembly under the requested target options. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
