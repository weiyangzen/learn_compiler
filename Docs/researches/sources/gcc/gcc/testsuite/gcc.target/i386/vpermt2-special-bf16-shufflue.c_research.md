# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vpermt2-special-bf16-shufflue.c

## Purpose
- Validates vector permutation lowering, usually by comparing `__builtin_shuffle` results against scalar expectations or by generating exhaustive shuffle test cases.

## Important APIs/Data Structures
- Defines the executable test surface in `foo0, foo1, foo2` and related helper routines.
- Important compiler-exposed entry points are `__builtin_shufflevector, _size`; these are the operations the test is really gating.
- Data representation relies on local typedefs/aggregate wrappers that shape the test data layout and vector types declared with `vector_size(16)` and related widths.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-O2 -mavx512bf16 -mavx512vl`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler-times "vpermi2w" 3`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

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
- Key flags: `-O2 -mavx512bf16 -mavx512vl`.
- Primary pass/fail signal: `scan-assembler-times "vpermi2w" 3`.
