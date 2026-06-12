# Research: sources/gcc/gcc/testsuite/gcc.target/mips/r10k-cache-barrier-15.c

## Purpose
R10000 cache-barrier insertion test that checks whether GCC emits the required `cache` serialization only for the address classes targeted by r10k-cache-barrier-15.c.

## Important APIs/data structures
The file intentionally uses only minimal scalar declarations and DejaGnu directives; there are no reusable APIs beyond the test entry points themselves.

## Control flow
There is no substantial runtime control flow; the test is driven by declarations, initializers, or diagnostics that are validated after compilation.

## Dependencies
Backend configuration is primarily supplied by `-mr10k-cache-barrier=store -mips2`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. Diagnostic annotations tie the file to GCC front-end and ABI warning behavior, ensuring both the text and the trigger point remain stable.

## Risks
The main risk is backend drift: instruction selection may change in shape while still being correct, forcing the test to be updated alongside the implementation.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mr10k-cache-barrier=store -mips2`.
- Diagnostics: `dg-error` expects "requires.*cache.*instruction".
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
