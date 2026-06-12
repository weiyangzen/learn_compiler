# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/sibcall-unwind-2.c

## Purpose
- Validates IA-64 sibling-call optimization behavior, including unwind directives and restore records that must remain correct after tail-call conversion.

## Important APIs/Data Structures
- Defines the executable test surface in `rfc822_date`.
- Important compiler-exposed entry points are `_date`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -fno-omit-frame-pointer -w`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler-times "\\.restore sp" 1`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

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
- Key flags: `-O2 -fno-omit-frame-pointer -w`.
- Primary pass/fail signal: `scan-assembler-times "\\.restore sp" 1`.
