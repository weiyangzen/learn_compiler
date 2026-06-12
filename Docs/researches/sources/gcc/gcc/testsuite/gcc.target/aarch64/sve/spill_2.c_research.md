# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/spill_2.c

## Purpose
- This testcase stresses register allocation around vectorized loops, using positive and negative assembly scans to ensure constants, predicates, or induction helpers stay in registers instead of being spilled.
- Within the GCC AArch64 SVE testsuite, it is primarily a regression guard for vectorizer, instruction-selection, predicate-generation, or ABI-preservation behavior rather than for general application logic.

## Important APIs/Data Structures
- Macro-generated coverage is driven by `TEST_LOOP`, which expands the same source idea across multiple data widths, types, or operand variants.

## Control Flow
- The core control flow is loop-centric: the file presents one or more small kernels whose body shape is chosen to trigger a specific vectorizer or instruction-selection path.
- The observable pass/fail flow is “compile or assemble, then scan the resulting assembly for exact mnemonics, counts, or forbidden fallbacks”.

## Dependencies
- Compilation options encoded in the testcase: `-O2 -ftree-vectorize -msve-vector-bits=scalable`.
- Header/source dependencies visible in the file: `stdint.h`.
- DejaGNU mode selection comes from `{ dg-do compile }`, which determines whether the test is compile-only, assemble-only, or runtime hardware-gated.

## Integration Points
- The file’s integration point is the AArch64 SVE code-generation pipeline selected by the encoded test options and validated by the final scans.

## Risks
- The test is tightly coupled to current code-generation spelling, so benign instruction scheduling or mnemonic reshaping can fail the test even if semantics remain correct.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 8 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.
