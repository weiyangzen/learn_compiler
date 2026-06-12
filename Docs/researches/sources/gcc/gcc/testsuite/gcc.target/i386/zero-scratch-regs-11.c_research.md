# Research: sources/gcc/gcc/testsuite/gcc.target/i386/zero-scratch-regs-11.c

## Purpose
- Validates `-fzero-call-used-regs` handling on x86 by scanning assembler for the exact registers or instructions that should, or should not, be cleared in the function epilogue.

## Important APIs/Data Structures
- Defines the executable test surface in `foo, bar, main` and related helper routines.
- Important compiler-exposed entry points are `__builtin_abort`; these are the operations the test is really gating.

## Control Flow
- The driver requests `run` mode, so the test must survive compilation and then validate behavior at runtime through `main`, `abort`, `__builtin_trap`, or equivalent checks.
- Feature selection is controlled by compiler options `-O2 -fzero-call-used-regs=used-gpr`, which narrows the backend path under test.
- The body contains 2 explicit loops, which is important because these tests often depend on vectorization, repeated memory access, or iterative oracle construction.
- Observable correctness inside the C code is enforced with `abort` failure paths.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- When executed, integration extends to the host ISA: runtime tests rely on the compiled binary plus any effective-target or CPUID checks to avoid unsupported instruction traps on the test machine.

## Risks
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.

## Test/Build Signals
- Build mode: `run`.
- Key flags: `-O2 -fzero-call-used-regs=used-gpr`.
- Primary pass/fail signal comes from the runtime oracle in the C code, which aborts or traps on mismatch.
