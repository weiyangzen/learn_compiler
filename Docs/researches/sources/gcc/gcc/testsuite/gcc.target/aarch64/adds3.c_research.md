# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/adds3.c

## Purpose
Provides a focused AArch64 regression or code-generation test around `adds_ext, adds_shift_ext, main`.

## Important APIs/Data Structures
Top-level wrappers/helpers: `adds_ext(s64 a, int b, int c)`, `adds_shift_ext(s64 a, int b, int c)`, `main(void)`. Important local data includes `d`.

## Control Flow
Execution is case-by-case through `adds_ext`, `adds_shift_ext`, `main`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection. Where `main` exists, it usually just dispatches to one or more `exec_*` helpers and relies on check macros or `abort` for failure signaling.

## Dependencies
No explicit headers are included here; the file depends on surrounding macro context or GCC built-ins. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences.

## Test/Build Signals
DejaGnu signals: `{ dg-do run }`; `{ dg-options "-O2 --save-temps -fno-inline" }`; `{ dg-final { scan-assembler-times "adds\tx\[0-9\]+, x\[0-9\]+, w\[0-9\]+, sxtw" 2 } }`. Successful coverage here requires runtime execution in addition to successful compilation, usually on an AArch64 target, emulator, or simulator configured with the requested extensions. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
