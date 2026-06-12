# Research: sources/gcc/gcc/testsuite/gcc.target/mips/r10k-cache-barrier-2.c

## Purpose
Test that stores to constant cached addresses are protected by cache barriers. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Preprocessor helpers: `TEST`.

## Control flow
There is no substantial runtime control flow; the test is driven by declarations, initializers, or diagnostics that are validated after compilation.

## Dependencies
Backend configuration is primarily supplied by `-mabi=64 -mr10k-cache-barrier=store`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. Execution- or volatility-sensitive tests rely on precise lowering; aggressive optimization or ABI changes can alter the observable pattern even when semantics stay correct.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mabi=64 -mr10k-cache-barrier=store`.
- Post-compile validation uses `assembler-times` x1. Representative patterns include `cache`.
