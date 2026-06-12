# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-cfa-3.c

## Purpose
This file tests stack-clash protection together with unwind CFA bookkeeping. It exists to ensure each stack-pointer adjustment in a probed prologue is matched by the expected `.cfi_def_cfa_offset` updates.

## Important APIs/Data Structures
- Direct includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-prologue-16.c` (also in this work item).

## Control Flow
There is no independent control flow here. The translation unit changes compilation conditions and then includes `stack-check-prologue-16.c`, so the included program supplies the executable logic.

## Dependencies
- Quoted includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-prologue-16.c` is a directly included listed source/helper.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O3 -fopenmp-simd -march=armv8-a+sve -fstack-clash-protection --param stack-clash-protection-guard-size=16 -funwind-tables`; requirements `/* { dg-require-effective-target supports_stack_clash_protection } */`.
- Final verification: 3 assembler count check(s).
