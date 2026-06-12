# Research: sources/gcc/gcc/testsuite/gcc.target/i386/addr-space-typeck-2.c

## Purpose
This file is a run-time address-space type-checking testcase for frontend diagnostics and qualifier safety. It focuses on whether the backend accepts the source and lowers it in the expected target mode.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `_bad_call`, `_seg_gs`, which are the direct surface being validated.
- Key callable units in the file are `test_bad_call()`, which embody the operation sequence the test wants GCC to lower.

## Control Flow
- The control flow is intentionally straight-line so any backend difference maps directly to instruction selection or calling-convention handling.
- Execution centers on `test_bad_call()`, with each function isolating one code-generation scenario.

## Dependencies
- The file is mostly self-contained and depends on the DejaGnu directives plus the compiler-provided x86 target environment more than on external headers.
- Build-time dependencies include explicit compiler mode selection via `dg-options "-std=gnu90 -fdiagnostics-show-caret" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.

## Risks
- The main risk is false failure from tightly specified target text patterns: the testcase often distinguishes exact lowering strategies, not just semantic equivalence.

## Test/Build Signals
- Build flags: `dg-options "-std=gnu90 -fdiagnostics-show-caret" `.
