# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-alloca-10.c

## Purpose
This file checks AArch64 stack-clash probing for an `alloca` path with `SIZE` defined as `127.5 * 64 * 1024`. It relies on the shared header to create a stack allocation and then verifies that GCC emits the right probe count and placement for this size class.

## Important APIs/Data Structures
- Direct includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-alloca.h` (also in this work item).

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- Quoted includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-alloca.h` is a directly included listed source/helper.
- A preprocessor `SIZE` definition is part of the contract; the included helper code changes meaning based on that macro.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O2 -fstack-clash-protection --param stack-clash-protection-guard-size=16`; requirements `/* { dg-require-effective-target supports_stack_clash_protection } */`.
- Final verification: 1 assembler count check(s).
