# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vperm-v4si-2-sse4.c

## Purpose
- Validates vector permutation lowering, usually by comparing `__builtin_shuffle` results against scalar expectations or by generating exhaustive shuffle test cases.

## Important APIs/Data Structures
- Includes `vperm-v4si-2.c` to reach target intrinsics or shared test harness helpers.

## Control Flow
- The driver requests `run` mode, so the test must survive compilation and then validate behavior at runtime through `main`, `abort`, `__builtin_trap`, or equivalent checks.
- Feature selection is controlled by effective-target gates `sse4` and compiler options `-O -msse4`, which narrows the backend path under test.

## Dependencies
- Direct source dependencies are the included headers `vperm-v4si-2.c`.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.

## Test/Build Signals
- Build mode: `run`.
- Key flags: `-O -msse4`.
- Effective-target guards: `sse4`.
