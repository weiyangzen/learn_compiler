# Research: sources/gcc/gcc/testsuite/gcc.target/i386/align-limit.c

## Purpose
This file is a compile-only alignment testcase covering stack, data, or entry-point alignment behavior. It verifies success by scanning assembly or dump output for specific backend patterns.

## Important APIs/Data Structures
- The central APIs are the target intrinsics `_func`, which are the direct surface being validated.
- Key callable units in the file are `test_func()`, which embody the operation sequence the test wants GCC to lower.

## Control Flow
- The testcase uses 1 loop construct(s) to drive repeated operations or select expected/unsupported paths.
- Execution centers on `test_func()`, with each function isolating one code-generation scenario.
- For non-runtime confirmation, DejaGnu `dg-final` scans act as the final decision point by matching emitted assembly or dump text.

## Dependencies
- The file is mostly self-contained and depends on the DejaGnu directives plus the compiler-provided x86 target environment more than on external headers.
- Build-time dependencies include explicit compiler mode selection via `dg-options "-O2 -falign-functions=64 -flimit-function-alignment -march=amdfam10 -fcf-protection=none" `.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.

## Risks
- The main risk is false failure from tightly specified target text patterns: the testcase often distinguishes exact lowering strategies, not just semantic equivalence.
- Assembly/dump scans may need adjustment when instruction scheduling, alternative canonical mnemonics, or dump formatting changes without breaking correctness.

## Test/Build Signals
- Test mode: `dg-do compile `.
- Build flags: `dg-options "-O2 -falign-functions=64 -flimit-function-alignment -march=amdfam10 -fcf-protection=none" `.
- Post-build checks: `scan-assembler ".p2align 6,,1"`; `scan-assembler-not ".p2align 6,,63"`.
