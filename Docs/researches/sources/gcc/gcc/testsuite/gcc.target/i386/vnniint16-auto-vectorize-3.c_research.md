# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vnniint16-auto-vectorize-3.c

## Purpose
- Exercises x86 vectorizer pattern selection and checks that scalar loops are lowered into the expected SIMD operations under the requested ISA flags.

## Important APIs/Data Structures
- Includes `vnniint16-auto-vectorize-1.c` to reach target intrinsics or shared test harness helpers.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-mavx10.2 -O2`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "vpdpwusd\t"; scan-assembler "vpdpwuud\t"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- Direct source dependencies are the included headers `vnniint16-auto-vectorize-1.c`.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-mavx10.2 -O2`.
- Primary pass/fail signal: `scan-assembler "vpdpwusd\t"` plus additional scan directives.
