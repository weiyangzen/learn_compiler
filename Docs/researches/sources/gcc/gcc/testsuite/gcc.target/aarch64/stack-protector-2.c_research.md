# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-2.c

## Purpose
This file tests AArch64 stack-protector behavior, either as runtime canary validation or as code-shape verification for canary loads/stores. The goal is to catch regressions in guard placement, guard source selection, or register save/restore strategy.

## Important APIs/Data Structures
- Direct includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-1.c` (also in this work item).

## Control Flow
There is no independent control flow here. The translation unit changes compilation conditions and then includes `stack-protector-1.c`, so the included program supplies the executable logic.

## Dependencies
- Quoted includes: `sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-1.c` is a directly included listed source/helper.

## Integration Points
The file integrates with the AArch64 target testsuite as a focused regression for one backend or diagnostics path.

## Risks
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.
- Runtime tests require execution on a suitable AArch64 target; failures can come from environment or ABI issues as well as compiler regressions.

## Test/Build Signals
- Mode: `run`.
- Configuration signals: options `-fstack-protector-all -O2 -fpic`; requirements `/* { dg-require-effective-target fstack_protector } */`; `/* { dg-require-effective-target fpic } */`.
- Final verification: no `dg-final` clauses in this file; the main signal is whether compilation or execution succeeds under the requested options.
