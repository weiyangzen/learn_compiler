# Research: sources/gcc/gcc/testsuite/gcc.target/i386/xop-vpermil2ps-256-1.c

## Purpose
- Validates vector permutation lowering, usually by comparing `__builtin_shuffle` results against scalar expectations or by generating exhaustive shuffle test cases.

## Important APIs/Data Structures
- Includes `xop-check.h, x86intrin.h` to reach target intrinsics or shared test harness helpers.
- Defines the executable test surface in `select2sp, sel_and_condzerosp, xop_test` and related helper routines.
- Uses macro helpers such as `ZERO_MATCH` to compress repetitive assertions or test invocations.
- Important compiler-exposed entry points are `_and_condzerosp, _test, _mm256_loadu_ps, _mm256_loadu_si256, _mm256_permute2_ps, _union256`; these are the operations the test is really gating.

## Control Flow
- The driver requests `run` mode, so the test must survive compilation and then validate behavior at runtime through `main`, `abort`, `__builtin_trap`, or equivalent checks.
- Feature selection is controlled by effective-target gates `xop` and compiler options `-O2 -mxop`, which narrows the backend path under test.
- The body contains 1 explicit loop, which is important because these tests often depend on vectorization, repeated memory access, or iterative oracle construction.
- Observable correctness inside the C code is enforced with `abort` failure paths.

## Dependencies
- Direct source dependencies are the included headers `xop-check.h, x86intrin.h`.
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
