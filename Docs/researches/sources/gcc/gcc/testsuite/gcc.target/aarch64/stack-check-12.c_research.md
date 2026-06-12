# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-12.c

## Purpose
This file checks AArch64 stack-clash protection for a hand-written stack frame or outgoing-argument scenario. The intent is to pin probe scheduling and probe counts for a specific frame growth pattern.

## Important APIs/Data Structures
- Named functions in this file: `frob`.
- Important data declarations include typedefs `unsigned`, `uint64_t`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- External linkage points referenced from this file include `extern void arf (uint64_t *, uint64_t *)`.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-O2 -fstack-clash-protection --param stack-clash-protection-guard-size=16 -fno-asynchronous-unwind-tables -fno-unwind-tables -fno-stack-protector`; requirements `/* { dg-require-effective-target supports_stack_clash_protection } */`.
- Final verification: 2 assembler count check(s).
