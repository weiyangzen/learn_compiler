# Research: sources/gcc/gcc/testsuite/gcc.target/mips/reorgbug-1.c

## Purpose
Targeted MIPS backend test for reorgbug-1.c, using a small source snippet to verify instruction selection, ABI behavior, or a previously reported regression.

## Important APIs/data structures
Top-level functions: `__ieee754_fmod`.
Key typedefs: `__int32_t`, `__uint32_t`, `value`.

## Control flow
Top-level flow is split across 1 small function(s): `__ieee754_fmod`. Conditional flow appears in `__ieee754_fmod`, which is how the test forces compare, branch, bit-test, or fused arithmetic patterns.

## Dependencies
Backend configuration is primarily supplied by `-msoft-float -mips2`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface.

## Risks
The main risk is backend drift: instruction selection may change in shape while still being correct, forcing the test to be updated alongside the implementation.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-msoft-float -mips2`.
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
