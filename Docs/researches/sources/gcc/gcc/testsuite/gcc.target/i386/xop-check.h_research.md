# Research: sources/gcc/gcc/testsuite/gcc.target/i386/xop-check.h

## Purpose
- Exercises AMD XOP intrinsics or vector lowering patterns, usually with runtime ISA checks or scan directives to confirm the intended XOP instruction is used.

## Important APIs/Data Structures
- Includes `stdlib.h, cpuid.h, m256-check.h` to reach target intrinsics or shared test harness helpers.
- Defines the executable test surface in `__attribute__, main` and related helper routines.
- Important compiler-exposed entry points are `_test, __get_cpuid`; these are the operations the test is really gating.

## Control Flow
- Control flow is minimal by design: a tiny reproducer is compiled under fixed target flags and the testsuite harness decides pass/fail from the resulting output.

## Dependencies
- Direct source dependencies are the included headers `stdlib.h, cpuid.h, m256-check.h`.

## Integration Points
- It integrates as shared harness code, centralizing runtime CPU-feature probing so individual XOP tests can focus on instruction semantics instead of CPUID plumbing.
- When executed, integration extends to the host ISA: runtime tests rely on the compiled binary plus any effective-target or CPUID checks to avoid unsupported instruction traps on the test machine.

## Risks
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.

## Test/Build Signals
- The test relies on standard GCC testsuite compilation success as its minimal build signal.
