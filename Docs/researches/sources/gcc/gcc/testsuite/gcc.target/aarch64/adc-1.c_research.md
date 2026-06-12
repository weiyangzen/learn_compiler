# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/adc-1.c

## Purpose
Provides a focused AArch64 regression or code-generation test around `test_si, test_di`.

## Important APIs/Data Structures
Top-level wrappers/helpers: `test_si(void)`, `test_di(void)`.

## Control Flow
Execution is case-by-case through `test_si`, `test_di`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
No explicit headers are included here; the file depends on surrounding macro context or GCC built-ins. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O2" }`; `{ dg-final { scan-assembler "adc\tw\[0-9\]*, w\[0-9\]*, w\[0-9\]*\n" } }`; `{ dg-final { scan-assembler "adc\tx\[0-9\]*, x\[0-9\]*, x\[0-9\]*\n" } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
