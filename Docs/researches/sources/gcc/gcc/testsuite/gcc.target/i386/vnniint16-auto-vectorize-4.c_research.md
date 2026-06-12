# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vnniint16-auto-vectorize-4.c

## Purpose
- Exercises x86 vectorizer pattern selection and checks that scalar loops are lowered into the expected SIMD operations under the requested ISA flags.

## Important APIs/Data Structures
- Includes `vnniint16-auto-vectorize-2.c` to reach target intrinsics or shared test harness helpers.
- Uses macro helpers such as `N, AVX10_2, AVX10_SCALAR, AVX512F_LEN, TEST, CHECK` to compress repetitive assertions or test invocations.

## Control Flow
- The driver requests `run` mode, so the test must survive compilation and then validate behavior at runtime through `main`, `abort`, `__builtin_trap`, or equivalent checks.
- Feature selection is controlled by effective-target gates `avx10_2` and compiler options `-O2 -march=x86-64-v3 -mavx10.2`, which narrows the backend path under test.

## Dependencies
- Direct source dependencies are the included headers `vnniint16-auto-vectorize-2.c`.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.

## Test/Build Signals
- Build mode: `run`.
- Key flags: `-O2 -march=x86-64-v3 -mavx10.2`.
- Effective-target guards: `avx10_2`.
