# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-6.c

## Purpose
This file tests AArch64 stack-protector behavior, either as runtime canary validation or as code-shape verification for canary loads/stores. The goal is to catch regressions in guard placement, guard source selection, or register save/restore strategy.

## Important APIs/Data Structures
- Direct includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-5.c` (also in this work item).

## Control Flow
There is no independent control flow here. The translation unit changes compilation conditions and then includes `stack-protector-5.c`, so the included program supplies the executable logic.

## Dependencies
- Quoted includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-5.c` is a directly included listed source/helper.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-fstack-protector-all -O2 -fpic`; requirements `/* { dg-require-effective-target fpic } */`.
- Final verification: 1 assembler count check(s).
