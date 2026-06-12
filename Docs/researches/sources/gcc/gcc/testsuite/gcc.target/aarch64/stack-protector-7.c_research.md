# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-7.c

## Purpose
This file tests AArch64 stack-protector behavior, either as runtime canary validation or as code-shape verification for canary loads/stores. The goal is to catch regressions in guard placement, guard source selection, or register save/restore strategy.

## Important APIs/Data Structures
- Named functions in this file: `f`.
- Key callable APIs are intrinsics `volatile`, `value`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: `compile`.
- Configuration signals: options `-fstack-protector-all -mstack-protector-guard=sysreg -mstack-protector-guard-offset=16 -mstack-protector-guard-reg=tpidr_el0 -O2`.
- Final verification: 3 assembler count check(s).
