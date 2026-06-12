# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/shrn-2.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vrshrn_high_n_u64, vrshrn_n_u64`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vrshrn_high_n_u64`, `vrshrn_n_u64`. Top-level wrappers/helpers: `foo(uint64x2_t a, uint64x2_t b)`.

## Control Flow
Execution is case-by-case through `foo`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-final`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile { target { aarch64*-*-* } } }`; `{ dg-final { scan-assembler-times {\traddhn\t} 1 } }`; `{ dg-final { scan-assembler-times {\traddhn2\t} 1 } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
