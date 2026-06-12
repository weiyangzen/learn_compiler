# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10-check.h

## Purpose
- This header provides the common AVX10 runtime test entrypoint used by AVX10 run cases in `gcc.target/i386`.
- It centralizes CPU feature gating, OS-state validation, and dispatch to width-specific test functions so individual AVX10 cases can focus on the operation under test.

## Important APIs/data structures
- Preprocessor surface: DO_TEST.
- Named functions: do_test, check_osxsave, main.
- Intrinsics/builtins referenced: __builtin_cpu_supports.
- Key entrypoints are `DO_TEST`, `do_test`, `check_osxsave`, and `main`, with `test_512`/`test_256`/`test_128` declared as width-specific hooks.

## Control flow
- The generated `main` first gates execution on `__builtin_cpu_supports` and `avx10_os_support()`, then calls `DO_TEST`, which dispatches to 512-bit code and optionally 256/128-bit paths.

## Dependencies
- Direct includes: stdlib.h, cpuid.h, m512-check.h, avx10-os-support.h.
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- It is the runtime bridge between individual AVX10 test translation units and shared OS/CPU capability checks.
- Runtime-gated cases integrate with host feature discovery, which keeps the same source portable across builders that lack AVX10 execution support.

## Risks
- The main risk is regression drift between the intrinsic form being tested and the exact backend pattern the file expects GCC to emit.

## Test/build signals
- File variant: header.
- Runtime signal: unsupported hosts are skipped cleanly instead of failing the suite.
