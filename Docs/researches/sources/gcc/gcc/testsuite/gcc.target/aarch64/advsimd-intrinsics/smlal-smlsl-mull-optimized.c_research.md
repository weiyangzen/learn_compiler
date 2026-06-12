# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/smlal-smlsl-mull-optimized.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior for `vmlal_n_s16, vmlsl_n_s16, vmull_n_s16, vmull_n_u16`, typically by comparing vector results or scanning the generated assembler.

## Important APIs/Data Structures
Primary intrinsic surface: `vmlal_n_s16`, `vmlsl_n_s16`, `vmull_n_s16`, `vmull_n_u16`. Top-level wrappers/helpers: `add(int32x4_t acc, int16x4_t b, int16x4_t c)`, `sub(int32x4_t acc, int16x4_t b, int16x4_t c)`, `smull(int16x4_t b, int16x4_t c)`, `umull(uint16x4_t b, uint16x4_t c)`.

## Control Flow
Execution is case-by-case through `add`, `sub`, `smull`, `umull`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-final`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile { target aarch64-*-* } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" {-O[^0]} } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
