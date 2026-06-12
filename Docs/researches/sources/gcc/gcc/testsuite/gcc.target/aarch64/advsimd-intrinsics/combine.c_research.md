# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/combine.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vcombine_s32, vgetq_lane_s32`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vcombine_s32`, `vgetq_lane_s32`. Top-level wrappers/helpers: `foo(int32x2_t a, int32x2_t b)`. Important local data includes `c`.

## Control Flow
Execution is case-by-case through `foo`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-final`, `dg-skip-if`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface. The LTO-focused variant also covers link-time integration, not just per-translation-unit expansion.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile { target { aarch64*-*-* } } }`; `{ dg-final { check-function-bodies "**" "" {-O[^0]} } }`; `{ dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
