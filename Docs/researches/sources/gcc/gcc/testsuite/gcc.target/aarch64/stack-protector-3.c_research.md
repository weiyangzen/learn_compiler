# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-3.c

## Purpose
This file tests AArch64 stack-protector behavior, either as runtime canary validation or as code-shape verification for canary loads/stores. The goal is to catch regressions in guard placement, guard source selection, or register save/restore strategy.

## Important APIs/Data Structures
- Named functions in this file: `f`, `main`.
- Key callable APIs are builtins `__builtin_abort`.

## Control Flow
This file has executable control flow driven by `main`, which runs the scenario and aborts on the first mismatch or unexpected path. It also defines helper routines such as `f`.

## Dependencies
- External linkage points referenced from this file include `extern volatile long *stack_chk_guard_ptr`.

## Integration Points
The file integrates with the AArch64 target testsuite as a focused regression for one backend or diagnostics path.

## Risks
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.
- Runtime tests require execution on a suitable AArch64 target; failures can come from environment or ABI issues as well as compiler regressions.

## Test/Build Signals
- Mode: `run`.
- Configuration signals: options `-fstack-protector-all -O2`; requirements `/* { dg-require-effective-target fstack_protector } */`.
- Final verification: no `dg-final` clauses in this file; the main signal is whether compilation or execution succeeds under the requested options.
