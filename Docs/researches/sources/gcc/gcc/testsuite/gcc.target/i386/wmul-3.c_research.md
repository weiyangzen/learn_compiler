# Research: sources/gcc/gcc/testsuite/gcc.target/i386/wmul-3.c

## Purpose
- Exercises wide or packed multiply lowering on x86 and verifies that the backend selects the intended instruction form rather than a fallback sequence.

## Important APIs/Data Structures
- Includes `stdint.h, string.h` to reach target intrinsics or shared test harness helpers.
- Defines the executable test surface in `uint64_to_ascii_ta7_32_base100`.
- Important compiler-exposed entry points are `_to_ascii_ta7_32_base100`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -march=sandybridge`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler-times "imulq" 11`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- Direct source dependencies are the included headers `stdint.h, string.h`.
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-O2 -march=sandybridge`.
- Primary pass/fail signal: `scan-assembler-times "imulq" 11`.
