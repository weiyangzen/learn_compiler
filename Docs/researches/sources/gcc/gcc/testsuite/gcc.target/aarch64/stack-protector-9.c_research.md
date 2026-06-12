# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-protector-9.c

## Purpose
This file tests AArch64 stack-protector behavior, either as runtime canary validation or as code-shape verification for canary loads/stores. The goal is to catch regressions in guard placement, guard source selection, or register save/restore strategy.

## Important APIs/Data Structures
- Named functions in this file: `main`.
- Key callable APIs are builtins `__builtin_printf`.

## Control Flow
Control flow is otherwise straight-line across 1 local function definition(s). The interesting behavior comes from data layout, calling convention, or instruction selection rather than branching.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- Stack-layout tests are especially sensitive to optimization level, unwind-table options, sanitizer instrumentation, frame-pointer policy, and ABI details.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Configuration signals: options `-O2 -mcpu=neoverse-v1 -fstack-protector-all`.
- Final verification: inline regex body checking.
