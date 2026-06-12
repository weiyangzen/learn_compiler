# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/ignored_return_1.c

## Purpose
Validates AdvSIMD intrinsic lowering and/or runtime behavior through shared harness code and expected-result data.

## Important APIs/Data Structures
Top-level wrappers/helpers: `foo(void)`.

## Control Flow
Execution is case-by-case through `foo`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`. These tests also depend on the local AdvSIMD support headers and on the presence of the relevant AArch64/ARM feature macros exposed by `arm_neon.h`.

## Integration Points
The file plugs into the shared AdvSIMD harness through common support headers, expected-result buffers, and DejaGnu directives that decide whether the case is compile-only, assemble-only, or executable.

## Risks
Shared harness files concentrate maintenance risk because a small macro or reference-buffer change can affect many concrete tests simultaneously.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile { target { aarch64*-*-* } } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text.
