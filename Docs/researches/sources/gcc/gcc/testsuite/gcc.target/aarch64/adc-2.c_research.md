# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/adc-2.c

## Purpose
Provides a focused AArch64 regression or code-generation test around `ltu_add, gtu_add, leu_add, geu_add, ...`.

## Important APIs/Data Structures
Top-level wrappers/helpers: `ltu_add(unsigned long a, unsigned long b, unsigned long c, unsigned long d)`, `gtu_add(unsigned long a, unsigned long b, unsigned long c, unsigned long d)`, `leu_add(unsigned long a, unsigned long b, unsigned long c, unsigned long d)`, `geu_add(unsigned long a, unsigned long b, unsigned long c, unsigned long d)`, `equ_add(unsigned long a, unsigned long b, unsigned long c, unsigned long d)`, `neu_add(unsigned long a, unsigned long b, unsigned long c, unsigned long d)`, `lt_add(long a, long b, long c, long d)`, `gt_add(long a, long b, long c, long d)`, ....

## Control Flow
Execution is case-by-case through `ltu_add`, `gtu_add`, `leu_add`, `geu_add`, `equ_add` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection. Where `main` exists, it usually just dispatches to one or more `exec_*` helpers and relies on check macros or `abort` for failure signaling.

## Dependencies
No explicit headers are included here; the file depends on surrounding macro context or GCC built-ins. Testsuite harness hooks: `dg-do`, `dg-options`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly.

## Risks
The main risk is drift between the regression being targeted and the minimal wrapper or template logic that the file actually exercises.

## Test/Build Signals
DejaGnu signals: `{ dg-do run }`; `{ dg-options "-O2" }`. Successful coverage here requires runtime execution in addition to successful compilation, usually on an AArch64 target, emulator, or simulator configured with the requested extensions.
