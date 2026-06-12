# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vshl-opt-7.c

## Purpose
Checks code-generation mapping for a single AdvSIMD shift intrinsic by compiling a minimal wrapper and scanning the assembler for the exact mnemonic/immediate form GCC should select. Top intent comments: none. Declared `dg-do` modes: assemble { target aarch64*-*-* }. Primary test label macros in this unit: none.

## Important APIs/data structures
Functions or generated entry points visible in this file: foo, vshlq_s32, vdupq_n_s32.

## Control flow
Control flow is minimal by design: a single wrapper function forwards its vector argument to one intrinsic, leaving the assembler scan as the real assertion. Visible structured control in this file includes 1 explicit `return` path(s).

## Dependencies
Direct includes: <arm_neon.h>. Required effective targets: none. Extra compiler or target options: --save-temps. Local include fragments named by this file: none. Cross-file dependencies that are also part of this work item: none. Most runtime tests additionally depend on the GCC DejaGnu harness and on helper macros from `arm-neon-ref.h` / `compute-ref-data.h` for vector declarations, loads, result buffers, and comparison routines.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives, target feature gates, and the standard AdvSIMD helper headers. Its key integration point is the backend assembler output, checked with `scan-assembler-times` rather than runtime execution. Skip or xfail conditions visible here: { dg-skip-if "no optimizations" { *-*-* } { "-O0" } { "" } }. `dg-final` assertions visible here: none.

## Risks
Assembler-string checks are brittle because backend mnemonic spelling, immediate formatting, or instruction selection strategy changes can fail the test even if generated code remains semantically correct.

## Test/build signals
Primary harness mode: assemble { target aarch64*-*-* }. Effective-target gates: none. Extra build flags: --save-temps. The file contains 2 `dg-final` checks, 0 expected warning directives, and 0 expected error directives. Success is an assemble-phase pass whose emitted assembly satisfies the `dg-final` scan pattern.
