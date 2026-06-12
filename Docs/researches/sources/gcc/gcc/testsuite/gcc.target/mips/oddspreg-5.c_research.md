# Research: sources/gcc/gcc/testsuite/gcc.target/mips/oddspreg-5.c

## Purpose
Check that -mno-odd-spreg is not supported with -mabi=64. The file keeps the source small so DejaGnu can validate the backend through emitted assembly or diagnostics.

## Important APIs/data structures
Top-level functions: `foo`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-mabi=64 -mno-odd-spreg -mhard-float`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. Diagnostic annotations tie the file to GCC front-end and ABI warning behavior, ensuring both the text and the trigger point remain stable.

## Risks
The main risk is backend drift: instruction selection may change in shape while still being correct, forcing the test to be updated alongside the implementation.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mabi=64 -mno-odd-spreg -mhard-float`.
- Diagnostics: `dg-error` expects "unsupported combination".
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
