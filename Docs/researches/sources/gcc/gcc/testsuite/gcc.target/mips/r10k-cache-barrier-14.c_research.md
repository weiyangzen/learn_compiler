# Research: sources/gcc/gcc/testsuite/gcc.target/mips/r10k-cache-barrier-14.c

## Purpose
Test that indirect calls are protected. This is testing for errors which can only happen in assembly generation. manually by using -ffat-lto-objects. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `foo`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `(-mips16) -mr10k-cache-barrier=store -ffat-lto-objects`. Target-mode helper macros visible in the source: `MIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. Diagnostic annotations tie the file to GCC front-end and ABI warning behavior, ensuring both the text and the trigger point remain stable.

## Risks
The main risk is backend drift: instruction selection may change in shape while still being correct, forcing the test to be updated alongside the implementation.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `(-mips16) -mr10k-cache-barrier=store -ffat-lto-objects`.
- Diagnostics: `dg-message` expects "sorry, unimplemented".
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
