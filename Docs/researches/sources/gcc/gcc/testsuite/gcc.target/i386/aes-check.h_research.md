# Research: sources/gcc/gcc/testsuite/gcc.target/i386/aes-check.h

## Purpose
This file is a run-time test harness/helper header for x86 feature-gated runtime validation. Rather than being a standalone testcase body, it supplies shared setup, gating, and reference helpers consumed by multiple nearby tests.

## Important APIs/Data Structures
- provides a CPUID-gated `main` wrapper that only calls the AES testcase on hosts advertising AES instructions.
- The central APIs are the target intrinsics `__attribute__`, `__get_cpuid`, `_test`, which are the direct surface being validated.
- Key callable units in the file are `__attribute__()`, `main()`, which embody the operation sequence the test wants GCC to lower.

## Control Flow
- `main()` queries CPUID, conditionally calls a noinline wrapper, and otherwise exits quietly so unsupported hosts skip the runtime body instead of failing spuriously.

## Dependencies
- Direct source dependencies are `stdio.h`, `stdlib.h` (abort and basic runtime support), `cpuid.h` (runtime CPUID helpers used to gate feature-dependent execution).
- Runtime execution depends on CPUID feature discovery so the test only exercises instructions that the current host and OS can actually support.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.
- Function attributes in the source intentionally couple the testcase to backend decisions such as inlining, interrupt handling, register preservation, or optimization level.

## Risks
- Feature-gated intrinsic tests can silently skip on unsupported hosts, which avoids false negatives but also reduces exercised coverage outside capable machines.

## Test/Build Signals
- The file relies mainly on successful compilation in the configured target mode as its pass condition.
