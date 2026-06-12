# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/cond_arith_6.c

## Purpose
- Compiles a focused AArch64 SVE vectorization testcase and validates that GCC lowers the source pattern to the intended SVE form.
- This file belongs to the `cond_arith` conditional-operation family, so the core requirement is that GCC fuse a predicated select-with-operation pattern instead of materializing a separate `sel` or redundant moves.

## Important APIs/Data Structures
- Primary functions/macros generated in this file include `f`.

## Control Flow
- The core control flow is a simple loop-shaped kernel chosen to be vectorizer-friendly, with the interesting behavior coming from the expression inside the loop body rather than from complex branching.
- Validation is externalized into `dg-final` scan directives, so the observable control flow is “compile, dump, then pattern-match” rather than execute-and-compare.

## Dependencies
- Compilation options encoded in the testcase: `-O3 -msve-vector-bits=128`.

## Integration Points
- It plugs into GCC’s AArch64 SVE vectorizer testsuite as one member of a numbered family, where nearby siblings vary predicate type, constant form, width, or operation while keeping the same semantic motif.

## Risks
- The test is tightly coupled to current code-generation spelling, so harmless backend reshaping could fail the scan even when semantics stay correct.

## Test/Build Signals
- Assembler-level pass criteria are encoded through 5 `scan-assembler*` directives, checking for exact SVE mnemonics, forbidden fallback sequences, or expected instruction counts.
