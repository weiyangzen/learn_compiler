# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/tls_1.c

## Purpose
- This testcase checks interaction between TLS loads and SVE vector registers in inline asm, with the assembly scan proving vector registers survive the TLS access path.
- Within the GCC AArch64 SVE testsuite, it is primarily a regression guard for vectorizer, instruction-selection, predicate-generation, or ABI-preservation behavior rather than for general application logic.

## Important APIs/Data Structures
- Primary functions/macros generated in this file include `f`.

## Control Flow
- The observable pass/fail flow is “compile or assemble, then scan the resulting assembly for exact mnemonics, counts, or forbidden fallbacks”.
- The interesting control-flow point is the TLS access itself: the test relies on the compiler not moving spills or loads across the thread-local reference in a way that would break the intended register-preservation property.

## Dependencies
- Compilation options encoded in the testcase: `-O2 -fPIC -msve-vector-bits=256`.
- Effective-target gating is explicit: `{ dg-require-effective-target fpic }`.

## Integration Points
- The test integrates with TLS lowering, PIC code generation, and vector register preservation across thread-local access sequences.

## Risks
- The test is tightly coupled to current code-generation spelling, so benign instruction scheduling or mnemonic reshaping can fail the test even if semantics remain correct.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 2 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.
