# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/rintnzx_1.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `__rint32zf, __rint32z, __rint32xf, __rint32x, __rint64zf, ...`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `__rint32zf`, `__rint32z`, `__rint32xf`, `__rint32x`, `__rint64zf`, `__rint64z`, `__rint64xf`, `__rint64x`. Top-level wrappers/helpers: `foo_32z_f32_scal(float a)`, `foo_32z_f64_scal(double a)`, `foo_32x_f32_scal(float a)`, `foo_32x_f64_scal(double a)`, `foo_64z_f32_scal(float a)`, `foo_64z_f64_scal(double a)`, `foo_64x_f32_scal(float a)`, `foo_64x_f64_scal(double a)`.

## Control Flow
Execution is case-by-case through `foo_32z_f32_scal`, `foo_32z_f64_scal`, `foo_32x_f32_scal`, `foo_32x_f64_scal`, `foo_64z_f32_scal` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O2 -march=armv8.5-a" }`; `{ dg-final { scan-assembler-times "frint32z\ts\[0-9\]+, s\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32z\td\[0-9\]+, d\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32x\ts\[0-9\]+, s\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32x\td\[0-9\]+, d\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint64z\ts\[0-9\]+, s\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint64z\td\[0-9\]+, d\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint64x\ts\[0-9\]+, s\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint64x\td\[0-9\]+, d\[0-9\]+\n" 1 } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
