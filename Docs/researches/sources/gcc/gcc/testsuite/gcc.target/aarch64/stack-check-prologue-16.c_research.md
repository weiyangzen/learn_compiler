# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-prologue-16.c

## Purpose
This file checks the exact prologue/probe strategy GCC emits for a particular stack-clash-protection scenario. The source sets up a fixed or macro-sized frame through the shared header and then validates whether probes should appear, how many should appear, and where they should land.

## Important APIs/Data Structures
- Named functions in this file: `f2`.
- Target-sensitive pragmas/attributes appear via `#pragma omp simd`.

## Control Flow
Control flow is loop-centric: the file contains 1 `for` loop(s). Those loops are the main driver for the optimizer or vectorizer pattern being tested.

## Dependencies
- Compilation depends on explicit target feature selection: #pragma omp simd.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O3 -fopenmp-simd -march=armv8-a+sve -fstack-clash-protection --param stack-clash-protection-guard-size=16`; requirements `/* { dg-require-effective-target supports_stack_clash_protection } */`.
- Final verification: 3 assembler count check(s).
