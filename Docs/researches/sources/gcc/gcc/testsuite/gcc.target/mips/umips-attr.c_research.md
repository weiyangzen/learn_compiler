# Research: sources/gcc/gcc/testsuite/gcc.target/mips/umips-attr.c

## Purpose
microMIPS code-generation test that verifies instruction selection and encoding constraints for the pattern exercised in umips-attr.c.

## Important APIs/data structures
Top-level functions: `foo`, `foo2`.

## Control flow
Top-level flow is split across 2 small function(s): `foo`, `foo2`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `(-mmicromips)`. Target-mode helper macros visible in the source: `MICROMIPS`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface.

## Risks
The main risk is backend drift: instruction selection may change in shape while still being correct, forcing the test to be updated alongside the implementation.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `(-mmicromips)`.
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
