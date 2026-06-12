# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-prologue-19.c

## Purpose
This file checks the exact prologue/probe strategy GCC emits for a particular stack-clash-protection scenario. The source sets up a fixed or macro-sized frame through the shared header and then validates whether probes should appear, how many should appear, and where they should land.

## Important APIs/Data Structures
- Named functions in this file: `test1`, `test2`, `test3`.
- Key callable APIs are intrinsics `volatile`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 3 conditional check(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Configuration signals: options `-O2 -fstack-clash-protection -fomit-frame-pointer --param stack-clash-protection-guard-size=12 -fsanitize=shadow-call-stack -ffixed-x18 -fno-stack-protector`; skips `/* { dg-skip-if "conflicts with x18" { aarch64-*-vxworks* } } */`.
- Final verification: inline regex body checking.
