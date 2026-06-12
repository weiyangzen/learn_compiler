# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vnni-auto-vectorize-1.c

## Purpose
- Exercises x86 vectorizer pattern selection and checks that scalar loops are lowered into the expected SIMD operations under the requested ISA flags.

## Important APIs/Data Structures
- Defines the executable test surface in `__attribute__`.
- Important compiler-exposed entry points are `_prod_hi, _prod_qi`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-mavx512f -mavx512vnni -mavx512vl -O2`, which narrows the backend path under test.
- The body contains 2 explicit loops, which is important because these tests often depend on vectorization, repeated memory access, or iterative oracle construction.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler "vpdpwssd\t"; scan-assembler "vpdpbusd\t"; scan-assembler-not "vpmaddwd\t"`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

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
- Key flags: `-mavx512f -mavx512vnni -mavx512vl -O2`.
- Primary pass/fail signal: `scan-assembler "vpdpwssd\t"` plus additional scan directives.
