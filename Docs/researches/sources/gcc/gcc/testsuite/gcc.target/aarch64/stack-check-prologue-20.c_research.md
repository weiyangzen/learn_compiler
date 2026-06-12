# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-prologue-20.c

## Purpose
This file is a wrapper variant of `stack-check-prologue-19.c` that recompiles the same prologue test under different flags. Its purpose is to keep the base stack-clash scenario valid when stack protector, shadow call stack, or frame-pointer policy changes the prologue shape.

## Important APIs/Data Structures
- Direct includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-prologue-19.c` (also in this work item).

## Control Flow
There is no independent control flow here. The translation unit changes compilation conditions and then includes `stack-check-prologue-19.c`, so the included program supplies the executable logic.

## Dependencies
- Quoted includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-prologue-19.c` is a directly included listed source/helper.

## Integration Points
The file integrates with the AArch64 target testsuite as a focused regression for one backend or diagnostics path.

## Risks
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Configuration signals: options `-O2 -fstack-protector-all -fstack-clash-protection -fomit-frame-pointer --param stack-clash-protection-guard-size=12 -fsanitize=shadow-call-stack -ffixed-x18`; skips `/* { dg-skip-if "conflicts with x18" { aarch64-*-vxworks* } } */`.
- Final verification: no `dg-final` clauses in this file; the main signal is whether compilation or execution succeeds under the requested options.
