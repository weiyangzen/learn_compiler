# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-prologue-14.c

## Purpose
This file checks the exact prologue/probe strategy GCC emits for a particular stack-clash-protection scenario. The source sets up a fixed or macro-sized frame through the shared header and then validates whether probes should appear, how many should appear, and where they should land.

## Important APIs/Data Structures
- Named functions in this file: `f`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 conditional check(s), 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- A preprocessor `SIZE` definition is part of the contract; the included helper code changes meaning based on that macro.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O2 -fstack-clash-protection --param stack-clash-protection-guard-size=16 -fomit-frame-pointer -momit-leaf-frame-pointer -fno-stack-protector`; requirements `/* { dg-require-effective-target supports_stack_clash_protection } */`.
- Final verification: 2 assembler count check(s).
