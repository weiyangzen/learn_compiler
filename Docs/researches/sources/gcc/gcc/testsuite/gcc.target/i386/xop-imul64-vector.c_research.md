# Research: sources/gcc/gcc/testsuite/gcc.target/i386/xop-imul64-vector.c

## Purpose
- Exercises AMD XOP intrinsics or vector lowering patterns, usually with runtime ISA checks or scan directives to confirm the intended XOP instruction is used.

## Important APIs/Data Structures
- Defines the executable test surface in `imul64, main` and related helper routines.
- Uses macro helpers such as `SIZE` to compress repetitive assertions or test invocations.
- Important compiler-exposed entry points are `__vector_size__`; these are the operations the test is really gating.
- Data representation relies on local typedefs/aggregate wrappers that shape the test data layout.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by effective-target gates `lp64` and compiler options `-O2 -mxop -mno-avx2 -ftree-vectorize -fno-vect-cost-model`, which narrows the backend path under test.
- The body contains 1 explicit loop, which is important because these tests often depend on vectorization, repeated memory access, or iterative oracle construction.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "vpmulld"; scan-assembler "vphadddq"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- It also depends on externally provided symbols such as `exit`, which are either libc functions or harness-visible declarations.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.
- When executed, integration extends to the host ISA: runtime tests rely on the compiled binary plus any effective-target or CPUID checks to avoid unsupported instruction traps on the test machine.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Runtime variants can become host-sensitive if the effective-target gate or local CPUID guard stops matching the instructions actually emitted by the compiler.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2 -mxop -mno-avx2 -ftree-vectorize -fno-vect-cost-model`.
- Effective-target guards: `lp64`.
- Primary pass/fail signal: `scan-assembler "vpmulld"` plus additional scan directives.
