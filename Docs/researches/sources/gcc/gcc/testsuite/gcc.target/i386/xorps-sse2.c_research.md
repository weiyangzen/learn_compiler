# Research: sources/gcc/gcc/testsuite/gcc.target/i386/xorps-sse2.c

## Purpose
- Checks that vector sign/zeroing idioms are recognized and emitted as `xorps` or related forms instead of longer move or load sequences.

## Important APIs/Data Structures
- Defines the executable test surface in `i`.
- Uses macro helpers such as `vector` to compress repetitive assertions or test invocations.
- Important compiler-exposed entry points are `_size`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O -msse2 -mno-sse3`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "xorps\[ \t\]"; scan-assembler-not "pxor"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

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
- Key flags: `-O -msse2 -mno-sse3`.
- Primary pass/fail signal: `scan-assembler "xorps\[ \t\]"` plus additional scan directives.
