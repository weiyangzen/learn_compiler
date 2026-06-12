# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vperm-v4si-1.c

## Purpose
- Validates vector permutation lowering, usually by comparing `__builtin_shuffle` results against scalar expectations or by generating exhaustive shuffle test cases.

## Important APIs/Data Structures
- Includes `isa-check.h, sse-os-support.h, vperm-4-1.inc` to reach target intrinsics or shared test harness helpers.
- Defines the executable test surface in `main`.
- Uses macro helpers such as `assert, TEST` to compress repetitive assertions or test invocations.
- Important compiler-exposed entry points are `__builtin_trap, __builtin_shuffle, _size, _isa, _os_support`; these are the operations the test is really gating.
- Data representation relies on local typedefs/aggregate wrappers that shape the test data layout and vector types declared with `vector_size(16)`.

## Control Flow
- The driver requests `run` mode, so the test must survive compilation and then validate behavior at runtime through `main`, `abort`, `__builtin_trap`, or equivalent checks.
- Feature selection is controlled by effective-target gates `sse2` and compiler options `-O -msse2`, which narrows the backend path under test.
- Observable correctness inside the C code is enforced with `memcmp` comparisons, `__builtin_trap` assertions.

## Dependencies
- Direct source dependencies are the included headers `isa-check.h, sse-os-support.h, vperm-4-1.inc`.
- It also depends on externally provided symbols such as `memcmp`, which are either libc functions or harness-visible declarations.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- When executed, integration extends to the host ISA: runtime tests rely on the compiled binary plus any effective-target or CPUID checks to avoid unsupported instruction traps on the test machine.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.
- Inline assembly constraints are easy to regress because small operand or reload changes may preserve correctness elsewhere while breaking this exact constraint contract.

## Test/Build Signals
- Build mode: `run`.
- Key flags: `-O -msse2`.
- Effective-target guards: `sse2`.
- Primary pass/fail signal comes from the runtime oracle in the C code, which aborts or traps on mismatch.
