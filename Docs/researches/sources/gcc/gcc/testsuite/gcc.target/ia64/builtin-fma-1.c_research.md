# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/builtin-fma-1.c

## Purpose
- Checks IA-64 fused multiply-add builtin support, associated feature macros, and the exact fused instruction mnemonics emitted for different sign combinations.

## Important APIs/Data Structures
- Defines the executable test surface in `f0, f1, f2, f3, f4, d0, d1, d2` and related helper routines.
- Important compiler-exposed entry points are `__builtin_fmaf, __builtin_fma`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler-times "fma\\." 4; scan-assembler-times "fms" 2; scan-assembler-times "fnma" 4`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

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
- Key flags: `-O`.
- Primary pass/fail signal: `scan-assembler-times "fma\\." 4` plus additional scan directives.
