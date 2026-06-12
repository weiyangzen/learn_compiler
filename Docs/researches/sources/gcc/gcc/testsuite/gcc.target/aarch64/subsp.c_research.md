# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/subsp.c

## Purpose
This file covers AArch64 subtraction-and-flags combining. It checks whether GCC uses `subs` when the subtraction result feeds a compatible condition, and avoids `subs` when a plain `sub` plus a different comparison semantics is required.

## Important APIs/Data Structures
- Named functions in this file: `f1`, `f2`.
- Key callable APIs are builtins `__builtin_alloca`.
- The expected low-level instruction vocabulary is anchored by `sub`.

## Control Flow
Control flow is otherwise straight-line across 2 local function definition(s). The interesting behavior comes from data layout, calling convention, or instruction selection rather than branching.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
DejaGNU assembler scans are used as the integration contract with the AArch64 backend. the integration point is the backend combiner/peephole/store-merging pipeline rather than a runtime library surface.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Configuration signals: options `-O -fno-stack-clash-protection`.
- Final verification: 2 direct assembler presence check(s).
