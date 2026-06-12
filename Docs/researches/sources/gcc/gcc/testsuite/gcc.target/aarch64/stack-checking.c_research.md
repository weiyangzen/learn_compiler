# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-checking.c

## Purpose
This is a runtime regression test for the generic `-fstack-check` implementation on AArch64 Linux. It exercises both `alloca` and fixed local arrays to confirm that stack checking preserves correct program behavior at run time.

## Important APIs/Data Structures
- Named functions in this file: `main`.
- Key callable APIs are builtins `__builtin_alloca`.

## Control Flow
This file has executable control flow driven by `main`, which runs the scenario and aborts on the first mismatch or unexpected path.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
The file integrates with the AArch64 target testsuite as a focused regression for one backend or diagnostics path.

## Risks
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.
- Runtime tests require execution on a suitable AArch64 target; failures can come from environment or ABI issues as well as compiler regressions.

## Test/Build Signals
- Mode: `run`.
- Configuration signals: options `-fstack-check`; requirements `/* { dg-require-stack-check "" } */`.
- Final verification: no `dg-final` clauses in this file; the main signal is whether compilation or execution succeeds under the requested options.
