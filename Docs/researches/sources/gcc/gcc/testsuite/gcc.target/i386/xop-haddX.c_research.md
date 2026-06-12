# Research: sources/gcc/gcc/testsuite/gcc.target/i386/xop-haddX.c

## Purpose
- Exercises AMD XOP intrinsics or vector lowering patterns, usually with runtime ISA checks or scan directives to confirm the intended XOP instruction is used.

## Important APIs/Data Structures
- Includes `xop-check.h, x86intrin.h, string.h` to reach target intrinsics or shared test harness helpers.
- Defines the executable test surface in `init_sbyte, init_sword, init_sdword, check_sbyte2word, check_sbyte2dword, check_sbyte2qword, check_sword2dword, check_sword2qword` and related helper routines.
- Uses macro helpers such as `NUM` to compress repetitive assertions or test invocations.
- Important compiler-exposed entry points are `_sbyte, _sword, _sdword, _sbyte2word, _sbyte2dword, _sbyte2qword, _sword2dword, _sword2qword`; these are the operations the test is really gating.

## Control Flow
- The driver requests `run` mode, so the test must survive compilation and then validate behavior at runtime through `main`, `abort`, `__builtin_trap`, or equivalent checks.
- Feature selection is controlled by effective-target gates `xop` and compiler options `-O2 -mxop`, which narrows the backend path under test.
- The body contains 21 explicit loops, which is important because these tests often depend on vectorization, repeated memory access, or iterative oracle construction.
- Observable correctness inside the C code is enforced with `abort` failure paths.

## Dependencies
- Direct source dependencies are the included headers `xop-check.h, x86intrin.h, string.h`.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.

## Test/Build Signals
- Build mode: `run`.
- Key flags: `-O2 -mxop`.
- Effective-target guards: `xop`.
- Primary pass/fail signal comes from the runtime oracle in the C code, which aborts or traps on mismatch.
