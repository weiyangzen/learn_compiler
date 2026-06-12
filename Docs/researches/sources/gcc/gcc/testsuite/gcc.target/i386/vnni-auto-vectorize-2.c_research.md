# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vnni-auto-vectorize-2.c

## Purpose
- Exercises x86 vectorizer pattern selection and checks that scalar loops are lowered into the expected SIMD operations under the requested ISA flags.

## Important APIs/Data Structures
- Includes `avx512f-check.h, vnni-auto-vectorize-1.c` to reach target intrinsics or shared test harness helpers.
- Defines the executable test surface in `__attribute__, init, vnni_test` and related helper routines.
- Uses macro helpers such as `DO_TEST, AVX512VNNI, AVX512VL, N` to compress repetitive assertions or test invocations.
- Important compiler-exposed entry points are `_test, _prod_hi_scalar, _prod_qi_scalar, _prod_hi, _prod_qi`; these are the operations the test is really gating.

## Control Flow
- The driver requests `run` mode, so the test must survive compilation and then validate behavior at runtime through `main`, `abort`, `__builtin_trap`, or equivalent checks.
- Feature selection is controlled by effective-target gates `avx512vnni, avx512vl` and compiler options `-O2 -mavx512vnni -mavx512vl`, which narrows the backend path under test.
- The body contains 3 explicit loops, which is important because these tests often depend on vectorization, repeated memory access, or iterative oracle construction.
- Observable correctness inside the C code is enforced with `abort` failure paths.

## Dependencies
- Direct source dependencies are the included headers `avx512f-check.h, vnni-auto-vectorize-1.c`.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.

## Test/Build Signals
- Build mode: `run`.
- Key flags: `-O2 -mavx512vnni -mavx512vl`.
- Effective-target guards: `avx512vnni, avx512vl`.
- Primary pass/fail signal comes from the runtime oracle in the C code, which aborts or traps on mismatch.
