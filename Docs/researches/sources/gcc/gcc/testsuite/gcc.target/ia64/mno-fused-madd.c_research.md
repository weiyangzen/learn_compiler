# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/mno-fused-madd.c

## Purpose
- Checks that IA-64 fused multiply-add is suppressed when disabled and that the compiler falls back to unfused sequences.

## Important APIs/Data Structures
- Defines the executable test surface in `foo01, foo02, foo03, foo04, foo05, foo06, foo07, foo08` and related helper routines.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -ffp-contract=off`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler-not "fma"; scan-assembler-not "fms"; scan-assembler-not "fnma"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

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
- Key flags: `-O2 -ffp-contract=off`.
- Primary pass/fail signal: `scan-assembler-not "fma"` plus additional scan directives.
