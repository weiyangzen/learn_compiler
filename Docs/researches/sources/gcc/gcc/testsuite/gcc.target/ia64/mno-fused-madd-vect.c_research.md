# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/mno-fused-madd-vect.c

## Purpose
- Checks that IA-64 fused multiply-add is suppressed when disabled and that the compiler falls back to unfused sequences.

## Important APIs/Data Structures
- Defines the executable test surface in `foo`.
- Uses macro helpers such as `N` to compress repetitive assertions or test invocations.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -ffp-contract=off -ftree-vectorize`, which narrows the backend path under test.
- The body contains 4 explicit loops, which is important because these tests often depend on vectorization, repeated memory access, or iterative oracle construction.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "fpmpy"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- It also depends on externally provided symbols such as `bar`, which are either libc functions or harness-visible declarations.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2 -ffp-contract=off -ftree-vectorize`.
- Primary pass/fail signal: `scan-assembler "fpmpy"`.
