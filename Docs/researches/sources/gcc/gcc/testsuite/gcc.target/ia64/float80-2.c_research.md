# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/float80-2.c

## Purpose
- Covers IA-64 handling of 80-bit extended floating-point values, including calling convention, layout, and code-generation edge cases.

## Important APIs/Data Structures
- Defines the executable test surface in `main`.

## Control Flow
- The driver requests `run` mode, so the test must survive compilation and then validate behavior at runtime through `main`, `abort`, `__builtin_trap`, or equivalent checks.
- Feature selection is controlled by compiler options `-minline-int-divide-max-throughput`, which narrows the backend path under test.
- Observable correctness inside the C code is enforced with `abort` failure paths.

## Dependencies
- It also depends on externally provided symbols such as `abort`, which are either libc functions or harness-visible declarations.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- When executed, integration extends to the host ISA: runtime tests rely on the compiled binary plus any effective-target or CPUID checks to avoid unsupported instruction traps on the test machine.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.

## Test/Build Signals
- Build mode: `run`.
- Key flags: `-minline-int-divide-max-throughput`.
- Primary pass/fail signal comes from the runtime oracle in the C code, which aborts or traps on mismatch.
