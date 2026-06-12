# Research: sources/gcc/gcc/testsuite/gcc.target/mips/umips-store16-1.c

## Purpose
microMIPS code-generation test that verifies instruction selection and encoding constraints for the pattern exercised in umips-store16-1.c.

## Important APIs/data structures
Top-level functions: `test_sb`, `test_sh`, `test_sw`.
Attributes that shape ABI or codegen: `noreturn`.

## Control flow
Top-level flow is split across 3 small function(s): `test_sb`, `test_sh`, `test_sw`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `(-mmicromips)`. Source-level attributes steering lowering: `noreturn`. Target-mode helper macros visible in the source: `MICROMIPS`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface.

## Risks
The main risk is backend drift: instruction selection may change in shape while still being correct, forcing the test to be updated alongside the implementation.

## Test/build signals
- `dg-do`: `assemble`.
- `dg-options`: `(-mmicromips)`.
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
