# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/sync-1.c

## Purpose
- Exercises IA-64 atomic or synchronization builtins and validates that the target-specific synchronization sequence compiles and links correctly.

## Important APIs/Data Structures
- Defines the executable test surface in `foo1, foo2, foo3` and related helper routines.
- Important compiler-exposed entry points are `__sync_lock_test_and_set, __sync_bool_compare_and_swap`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "xchg4 .*, r0"; scan-assembler "cmpxchg4.*, r0, .*"; scan-assembler "cmpxchg8.*, r0, .*" { target lp64`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2`.
- Primary pass/fail signal: `scan-assembler "xchg4 .*, r0"` plus additional scan directives.
