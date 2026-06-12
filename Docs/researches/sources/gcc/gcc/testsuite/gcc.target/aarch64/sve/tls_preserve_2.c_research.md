# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/tls_preserve_2.c

## Purpose
- This testcase repeats the TLS preservation check for a 256-bit vector type under SVE code generation, where exactly three vector spills are expected.
- Within the GCC AArch64 SVE testsuite, it is primarily a regression guard for vectorizer, instruction-selection, predicate-generation, or ABI-preservation behavior rather than for general application logic.

## Important APIs/Data Structures
- Primary functions/macros generated in this file include `foo`.

## Control Flow
- The observable pass/fail flow is “compile or assemble, then scan the resulting assembly for exact mnemonics, counts, or forbidden fallbacks”.
- The interesting control-flow point is the TLS access itself: the test relies on the compiler not moving spills or loads across the thread-local reference in a way that would break the intended register-preservation property.

## Dependencies
- Compilation options encoded in the testcase: `-O3 -fpic -msve-vector-bits=256 -fno-schedule-insns`.
- Effective-target gating is explicit: `{ dg-require-effective-target fpic }`; `{ dg-require-effective-target tls_native }`.
- DejaGNU mode selection comes from `{ dg-do compile }`, which determines whether the test is compile-only, assemble-only, or runtime hardware-gated.

## Integration Points
- The test integrates with TLS lowering, PIC code generation, and vector register preservation across thread-local access sequences.

## Risks
- The test is tightly coupled to current code-generation spelling, so benign instruction scheduling or mnemonic reshaping can fail the test even if semantics remain correct.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 1 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.
