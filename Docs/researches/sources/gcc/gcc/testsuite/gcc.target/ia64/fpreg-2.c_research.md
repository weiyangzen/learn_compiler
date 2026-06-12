# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/fpreg-2.c

## Purpose
- Exercises IA-64 floating-point register passing or allocation behavior in a focused regression test.

## Important APIs/Data Structures
- Defines the executable test surface in `g`.
- Important compiler-exposed entry points are `__alignof`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "ldf.fill"; scan-assembler "stf.spill"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.
- Because this is a minimized PR reproducer, future maintainers may not have much semantic context beyond the directives; that makes accidental weakening of the regression guard more likely.

## Test/Build Signals
- Build mode: `compile`.
- Primary pass/fail signal: `scan-assembler "ldf.fill"` plus additional scan directives.
