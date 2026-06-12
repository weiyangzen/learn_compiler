# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/adds2.c

## Purpose
Provides a focused AArch64 regression or code-generation test around `adds_si_test1, adds_si_test2, adds_si_test3, adds_di_test1, ...`.

## Important APIs/Data Structures
Top-level wrappers/helpers: `adds_si_test1(int a, int b, int c)`, `adds_si_test2(int a, int b, int c)`, `adds_si_test3(int a, int b, int c)`, `adds_di_test1(s64 a, s64 b, s64 c)`, `adds_di_test2(s64 a, s64 b, s64 c)`, `adds_di_test3(s64 a, s64 b, s64 c)`, `main(void)`. Important local data includes `d`.

## Control Flow
Execution is case-by-case through `adds_si_test1`, `adds_si_test2`, `adds_si_test3`, `adds_di_test1`, `adds_di_test2` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection. Where `main` exists, it usually just dispatches to one or more `exec_*` helpers and relies on check macros or `abort` for failure signaling.

## Dependencies
No explicit headers are included here; the file depends on surrounding macro context or GCC built-ins. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences.

## Test/Build Signals
DejaGnu signals: `{ dg-do run }`; `{ dg-options "-O2 --save-temps -fno-inline" }`; `{ dg-final { scan-assembler-not "adds\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+" } }`; `{ dg-final { scan-assembler "add\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+" } }`; `{ dg-final { scan-assembler-not "adds\tw\[0-9\]+, w\[0-9\]+, 4095" } }`; `{ dg-final { scan-assembler "add\tw\[0-9\]+, w\[0-9\]+, 4095" } }`; `{ dg-final { scan-assembler-not "adds\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, lsl 3" } }`; `{ dg-final { scan-assembler "add\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, lsl 3" } }`; `{ dg-final { scan-assembler-not "adds\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+" } }`; `{ dg-final { scan-assembler "add\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+" } }`; `{ dg-final { scan-assembler-not "adds\tx\[0-9\]+, x\[0-9\]+, 4096" } }`; `{ dg-final { scan-assembler "add\tx\[0-9\]+, x\[0-9\]+, 4096" } }`; `{ dg-final { scan-assembler-not "adds\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+, lsl 3" } }`; `{ dg-final { scan-assembler "add\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+, lsl 3" } }`. Successful coverage here requires runtime execution in addition to successful compilation, usually on an AArch64 target, emulator, or simulator configured with the requested extensions. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
